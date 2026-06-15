# Snapshot Isolation Read Semantics: YQL + Index + Graph Traversal

## BLUF

The behavior described — "conditional YQL query followed by concurrent insert/update on related edges, then a re-read that appears to miss part of the new data" — is **expected under the current design**. YouTrackDB implements a single isolation model: **Snapshot Isolation (SI)**. The snapshot is fixed once at `FrontendTransactionImpl.beginInternal()` and never refreshed. Every read within the transaction (record fetch, index lookup, graph traversal, LINKBAG iteration) uses this same immutable `AtomicOperationsSnapshot`. The "missing new data" is not a dirty read or a bug; it is the snapshot working as designed.

## 1. When the Snapshot Is Fixed

The snapshot is taken at **transaction begin**, not at query start, not at first read, and not per-statement.

```
FrontendTransactionImpl.beginInternal()
  → storage.startStorageTx()
    → AtomicOperationsManager.startAtomicOperation()
      → lastId = idGen.getLastId()                        // under segmentLock
      → snapshot = table.snapshotAtomicOperationTableState(lastId)
          captures: {minActiveTs, maxActiveTs, inProgressTxs, snapshotTs = lastId}
          → immutable AtomicOperationsSnapshot
```

The `segmentLock.sharedLock()` around `idGen.getLastId()` guarantees all operations with `commitTs <= lastId` have been registered before the snapshot is taken. No concurrent writer can slip in between `nextId()` and `startOperation()` for IDs the snapshot will see.

**The snapshot is never refreshed.** Subsequent queries, traversals, and reads within the same transaction all use this same `AtomicOperationsSnapshot`.

## 2. What Each Read Path Sees

### 2.1 Record Reads (full scan, RID fetch)

Lookup chain in `DatabaseSessionEmbedded.executeReadRecord()`:

1. `isDeletedInTx(rid)?` → "not found"
2. `tx.getRecord(rid)?` → transaction-local modified version (read-your-own-writes)
3. `localCache.findRecord(rid)?` → session-cached record
4. `storage.readRecord(rid, tx.getAtomicOperation())` → MVCC check against snapshot

At step 4, `isRecordVersionVisible(recordVersion, commitTs, snapshot)` applies:
- `recordVersion == commitTs` → visible (self-read)
- `recordTs < minActiveTs` → visible (committed before all active TXs)
- `recordTs > snapshotTs` → **invisible** (truly future)
- `recordTs > maxActiveTs` → visible (committed, not in-progress)
- `recordTs ∈ inProgressTxs` → invisible
- otherwise → visible

If invisible, `findHistoricalPositionEntry()` walks the snapshot index in descending version order to find the most recent visible version.

### 2.2 Index Lookups

`IndexOneValue.streamEntriesBetween()` merges two streams:

1. **Committed index entries** read via `storage.iterateIndexEntriesBetween(..., tx.getAtomicOperation())` — uses the same snapshot.
2. **Transaction-local index changes** from `tx.getIndexChangesInternal(name)` — applied as PUT/REMOVE overlay via `mergeTxAndBackedStreams()`.

Before the index lookup, `FetchFromIndexStep` calls `tx.preProcessRecordsAndExecuteCallCallbacks()`, which flushes pending dirty record operations through before-create/update/delete callbacks, computing index changes from dirty records. This ensures in-transaction mutations are reflected.

**The merge is sorted.** For each committed entry, transaction-local PUT overrides and REMOVE hides the committed entry. If `indexChanges.cleared` is true, only the transaction stream is returned.

### 2.3 Graph Traversal (LINKBAG, expand)

`VertexFromLinkBagIterator` bypasses edge record loading — reads the secondary RID directly from the LinkBag's `RidPair`, then loads the target vertex via:

```java
var transaction = session.getActiveTransaction();
var entity = transaction.loadEntity(rid);
```

This goes through `tx.loadRecord(rid)` → the same 4-level lookup chain. Every vertex and edge loaded during traversal sees the same snapshot.

### 2.4 Full Class Scan (no index)

`FetchFromClassExecutionStep` → `RecordIteratorCollections` → per-collection iteration:
1. Iterate tx-created records (negative RID positions) first.
2. Iterate storage records via `storage.browseCollection(collectionId, ..., () -> tx.getAtomicOperation())`.
3. Each record loaded via `session.executeReadRecord(rid, ...)` — same chain as §2.1.

## 3. Read Boundaries: Index + Link Traversal Combined

When a query uses both an index and a link traversal (e.g., `SELECT FROM V WHERE name = 'X'` followed by `expand(out('knows'))`), the read boundary is:

| Component | Snapshot Source | Sees Own TX Writes? | Sees Concurrent Commits? |
|---|---|---|---|
| Index lookup (committed entries) | `AtomicOperation` from `beginInternal()` | No (merged separately) | Only if committed before snapshot |
| Index lookup (tx overlay) | `tx.indexEntries` | Yes | N/A |
| Record fetch after index hit | Same `AtomicOperation` | Yes (via `tx.getRecord`) | Only if committed before snapshot |
| Graph traversal (edge list) | Same `AtomicOperation` | Yes | Only if committed before snapshot |
| Graph traversal (target vertex) | Same `AtomicOperation` | Yes | Only if committed before snapshot |

**The critical invariant**: all components share the same `AtomicOperation`. There is no point in the pipeline where the snapshot "advances" or where one component sees a newer state than another. If concurrent TX B commits after TX A's `beginInternal()`, TX A will not see TX B's changes — not in the index, not in the record, not in the edges, not in the vertices.

## 4. What the User's Scenario Looks Like

The described pattern:

1. TX A begins → snapshot fixed at T₁
2. TX A runs YQL conditional query → reads index + records → gets result set S₁
3. TX B (concurrent) inserts/updates related edges → commits at T₂ > T₁
4. TX A re-reads (same transaction) → still sees S₁, because snapshot is still T₁

This is **not a bug and not a dirty read**. It is snapshot isolation working correctly. The "missing new data" is data committed after the snapshot was taken.

If the user expects to see TX B's changes, they need to:
- Commit TX A, begin a new transaction, and re-query; or
- Use a separate session/transaction for the re-read.

## 5. Edge Cases and Subtle Behaviors

### 5.1 Read-Your-Own-Writes

A transaction always sees its own uncommitted writes via the `recordOperations` map and `indexEntries` overlay. This applies uniformly across record reads, index lookups, and graph traversal.

### 5.2 Schema Snapshot Is Independent

`getImmutableSchemaSnapshot()` returns the schema state at the session level, separate from the data snapshot. Schema changes by concurrent transactions may become visible mid-transaction even though data changes do not.

### 5.3 No Isolation Level Configuration

YouTrackDB implements only Snapshot Isolation. There is no `READ_COMMITTED`, `REPEATABLE_REPEATABLE`, or `SERIALIZABLE` setting. The system does not support read-committed behavior where a new read within the same transaction would see committed changes.

### 5.4 Serializable Anomalies

Snapshot Isolation permits write-skew anomalies (two transactions read overlapping data, make disjoint writes, and both commit). The system does not detect or prevent this.

### 5.5 Snapshot GC and the Low-Water-Mark

Long-running transactions hold back the global LWM, preventing eviction of old snapshot entries. The `StaleTransactionMonitor` warns about this. A transaction that runs for an unusually long time will accumulate increasingly stale snapshot entries, but will continue to function correctly.

### 5.6 Edge Snapshot Lifecycle

Edge collections use a separate snapshot index (`SharedLinkBagBTree`) with its own `SnapshotMarkerRID` and `TombstoneRID` handling. The visibility semantics are the same as record-level snapshots, but the cleanup and eviction are tracked independently.

## 6. Existing Test Coverage

### 6.1 Core Snapshot Isolation Index Tests (`core/src/test/java/.../core/tx/`)

| Test Class | Count | Coverage |
|---|---|---|
| `SnapshotIsolationIndexesUniqueTest` | ~17 | Repeatable-read, phantom prevention, ABA, delete+reinsert on UNIQUE index |
| `SnapshotIsolationIndexesNotUniqueTest` | ~20 | Same for NOTUNIQUE (multi-value) index |
| `SnapshotIsolationIndexesUniqueBetweenTest` | Several | Range query phantom prevention (UNIQUE) |
| `SnapshotIsolationIndexesNotUniqueBetweenTest` | Several | Range query phantom prevention (NOTUNIQUE) |
| `SnapshotIsolationIndexesUniqueMajorMinorTest` | Several | Open-ended range phantom prevention (UNIQUE) |
| `SnapshotIsolationIndexesNotUniqueMajorMinorTest` | Several | Open-ended range phantom prevention (NOTUNIQUE) |
| `SnapshotIsolationIndexes*SingleSidedRangeTest` | Several | Half-bounded range phantom prevention |
| `SnapshotIsolationIndexes*StreamTest` | 2 | `iterateEntriesBetween()` snapshot-consistent iteration |
| `SnapshotIsolationIndexesGetTest` | ~12 | `Index.getRids()` direct B-tree lookup path |
| `SnapshotIsolationIndexesNullKeyTest` | Several | Null property value snapshot isolation |
| `SnapshotIsolationIndexesSizeTest` | Several | Snapshot index size counter accuracy |
| `SnapshotIsolationIndexesRebuildTest` | 4 | Index queries after `REBUILD INDEX *` |

### 6.2 Concurrent Read/Write Tests

| Test Class | Coverage |
|---|---|
| `SnapshotIsolationIndexesConcurrentReadWriteTest` | Multi-threaded phantom prevention, same-key contention, monotonic count (UNIQUE + NOTUNIQUE) |
| `SnapshotIsolationIndexesConcurrentDeleteTest` | Double-delete tombstone, phantom resurrection from corrupt snapshot pair |

### 6.3 Transaction-Level Tests

| Test Class | Coverage |
|---|---|
| `TransactionTest` (core) | 40+ tests: snapshot isolation, concurrent update, edge snapshot, SQL query isolation, index query isolation, multi-reader independence, rollback isolation, stress tests |
| `TransactionConsistencyTest` (tests) | MVCC version conflict + atomic rollback, read-your-own-writes, cross-session cache consistency |
| `TransactionAtomicTest` (tests) | Direct MVCC version check, unique index atomicity |
| `ConcurrentUpdatesTest` (tests) | Optimistic concurrency control with retry, concurrent SQL UPDATE |
| `ConcurrentQueriesTest` (tests) | Concurrent query stability |
| `TransactionQueryIndexTests` | Read-your-own-writes via NOTUNIQUE and composite index |

### 6.4 Internal Snapshot Visibility

| Test Class | Coverage |
|---|---|
| `IndexesSnapshotVisibilityFilterTest` | ~50 unit tests for `lookupSnapshotRid()`, `visibilityFilter()`, cross-key leak, in-progress filtering, concurrent stress |
| `IndexesSnapshotClearTest` | DROP INDEX clears snapshot |
| `AbstractStorageSnapshotIndexQueryTest` | Snapshot query detection, LWM filtering, sub-snapshot factory |

### 6.5 Snapshot Cleanup

| Test Class | Coverage |
|---|---|
| `SnapshotIndexCleanupTest` | LWM-driven eviction of stale entries |
| `EdgeSnapshotLifecycleTest` | Full edge snapshot lifecycle |
| `EdgeSnapshotIndexCleanupTest` | Edge-specific eviction |
| `StaleTransactionMonitorTest` | Long-running TX detection, LWM lag metric |

### 6.6 Storage-Level Snapshot

| Test Class | Coverage |
|---|---|
| `SharedLinkBagBTreeSIReadPathTest` | Edge snapshot isolation read path |
| `SharedLinkBagBTreeVisibilityTest` | Edge visibility filter |
| `BTreeGetVisibleTest` | B-tree `getVisible()` path |
| `PaginatedCollectionV2OptimisticReadTest` | Optimistic read on paginated collections |

## 7. Coverage Gaps — Scenarios Most Easily Misunderstood

### Gap 1: Query → Concurrent Edge Insert → Re-traverse in Same TX

**Scenario**: TX A queries vertices, TX B concurrently inserts edges between those vertices and new targets, TX A traverses the same edges again within the same transaction.

**Expected**: TX A does not see TX B's new edges. The edge collection's snapshot was fixed at TX A's begin.

**Why easily misunderstood**: Users may assume that because the vertex was "found" in the query, its edges are "live" and would include new additions. They do not — the vertex's LINKBAG is read through the same snapshot.

**No existing test covers this exact sequence** (query → concurrent edge insert → re-traverse same vertex in same TX).

### Gap 2: Index Query → Concurrent Record Update → Re-read Same Record via Different Path

**Scenario**: TX A finds record R via index `idx(name)`. TX B updates R's non-indexed field. TX A reads R's full record (via the index hit, then via a direct `load(rid)`).

**Expected**: Both reads return the pre-update version. The index lookup and the record fetch share the same snapshot.

**Why easily misunderstood**: Users may think the index and the record store have separate consistency points. They do not — both go through the same `AtomicOperation`.

**Partially covered** by `TransactionTest.testSnapshotIsolation` (record-level), but not with the specific "same record accessed via index then via direct load" path.

### Gap 3: Mixed Index + Full Scan in Same Query

**Scenario**: A query uses an index for one predicate and a full class scan for another (e.g., OR conditions where one side is indexed and the other is not). Concurrent TX modifies records in both paths.

**Expected**: Both paths see the same snapshot. The full scan does not see newer data than the index path.

**Why easily misunderstood**: Users may assume different execution paths have different consistency guarantees. They do not.

**No explicit test for mixed index + full-scan consistency within a single query.**

### Gap 4: Subquery Snapshot Inheritance

**Scenario**: A YQL query contains a subquery. The subquery executes after the outer query has already read some records. A concurrent TX commits between the outer and subquery execution.

**Expected**: The subquery uses the same transaction and same snapshot. It does not see the concurrent commit.

**Why easily misunderstood**: Users familiar with read-committed databases may expect the subquery to "re-read" at its own start time. It does not.

**Partially covered** by `testSISqlQueryIsolationMultiThread`, but not with explicit subquery semantics.

### Gap 5: Gremlin Traversal After Concurrent Schema Change

**Scenario**: TX A begins a Gremlin traversal. TX B concurrently adds a new property to the vertex class or creates a new edge class. TX A's traversal continues.

**Expected**: Data snapshot is unchanged. Schema snapshot (`getImmutableSchemaSnapshot()`) is session-scoped and may or may not reflect the change depending on when the session last refreshed its schema cache.

**Why easily misunderstood**: Schema and data have independent snapshot mechanisms. A traversal may see a new property definition in the schema but not see any data for that property (because the data snapshot predates the writes).

**No test covers schema-vs-data snapshot divergence during traversal.**

### Gap 6: Write-Skew Anomaly via Graph Traversal

**Scenario**: TX A reads vertex V and sees it has 3 edges. TX B reads the same vertex and sees 3 edges. TX A deletes one edge. TX B deletes a different edge. Both commit. Result: vertex has 1 edge, but both TXs "decided" based on seeing 3.

**Expected**: This is a write-skew anomaly, permitted under Snapshot Isolation. The system does not detect or prevent it.

**Why easily misunderstood**: Users may assume the edge count they read is "locked" or that the system prevents conflicting decisions. It does not — only write-write conflicts on the same record are detected (via MVCC version check at commit).

**No test explicitly demonstrates write-skew through graph traversal.**

### Gap 7: Concurrent Edge Count vs. Actual Edge List

**Scenario**: TX A reads `vertex.countEdges(Direction.OUT)`. TX B concurrently adds an edge. TX A then iterates `vertex.getEdges(Direction.OUT)`.

**Expected**: Both the count and the iteration see the snapshot taken at TX A's begin. They are consistent with each other but stale relative to TX B's commit.

**Why easily misunderstood**: If users see a count of N and then iterate expecting N+1 (knowing a concurrent insert happened), they get confused. The count and iteration are consistent with each other, just both pre-date the concurrent change.

**Partially covered** by `testSIEdgeCountStabilityMultiThread` (count stability) but not the count-vs-iteration consistency check.

## 8. Summary

| Question | Answer |
|---|---|
| Is "missing new data" expected? | Yes — snapshot isolation means the transaction sees the state at `beginInternal()` time. |
| Is it a dirty read? | No — dirty reads are seeing uncommitted data. This is seeing a consistent but stale snapshot. |
| Does the snapshot refresh between queries? | No — fixed once at `beginInternal()`. |
| Do index and traversal share the same snapshot? | Yes — both use the same `AtomicOperation`. |
| Can a transaction see concurrent commits? | Only those committed before `beginInternal()`. Nothing after. |
| Are there isolation levels to switch? | No — only Snapshot Isolation exists. |
| Is write-skew prevented? | No — SI permits it. Only same-record write-write conflicts are detected. |
