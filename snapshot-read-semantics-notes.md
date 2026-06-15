# Snapshot read semantics under concurrent edge writes — analysis notes

Status: analysis only, no code change. Written to capture the current behavior so we can
decide later whether anything needs to move.

Caveat on completeness: mcp-steroid (IDE/PSI) was unreachable for this pass, so the
"no test covers X" claims below are grep-bounded, not find-usages-bounded. Treat them as
"no test surfaced by content search", not proof of absence.

## BLUF

The reported symptom — a YQL conditional query that "misses some newly inserted data" while
other transactions concurrently insert and update edges, yet shows no dirty/partial reads —
is the expected behavior of YouTrackDB's snapshot isolation, **provided the query runs in a
different transaction than the writers**. The reading transaction is pinned to a snapshot
horizon fixed at its read view; index entries, record bodies, and edge link-bags committed by
other transactions after that horizon are filtered out. This is snapshot isolation, not a
read fault.

## How the read boundary is built (current design)

Reads are illegal outside a transaction. `FrontendTransactionNoTx.loadRecord/getRecord/exists`
throw `NoTxRecordReadException` ("Read operation performed in no tx mode … Please start
transaction"). So both the query and the writers each run inside a transaction; there is no
live no-tx read path that could explain the symptom.

The transaction object buffers writes only. `FrontendTransactionImpl.getRecord(rid)`
(FrontendTransactionImpl.java:249) consults only the tx-local operation map; a plain read
falls through to `session.executeReadRecord(...)` (FrontendTransactionImpl.java:464). There is
no per-transaction "everything I read" snapshot map at this layer — read stability comes from
the storage-level visibility filter plus the session L1 cache, not from the tx record buffer.

Three read points, all filtered to the same snapshot horizon when they share one atomic
operation:

1. Index lookup → RIDs. `FetchFromIndexStep` emits key→RID pairs only
   (FetchFromIndexStep.java:104-105, 168), reading the B-tree under
   `transaction.getAtomicOperation()` (IndexOneValue.java:213-215). The B-tree scan applies a
   visibility filter keyed by snapshot version, so RIDs whose index entry was committed after
   the horizon are not returned. `getRids()` never surfaces internal `SnapshotMarkerRID` /
   `TombstoneRID` (asserted in SnapshotIsolationIndexesGetTest).
2. Record body load. `GetValueFromIndexEntryStep` wraps each RID in a `ResultInternal`
   (GetValueFromIndexEntryStep.java:84-85), so the body materializes lazily on first property
   touch. `DatabaseSessionEmbedded.executeReadRecord` resolves tx buffer → session L1 cache
   (`localCache.findRecord`, line 1106) → `storage.readRecord(rid, tx.getAtomicOperation())`
   (line 1143). The body returned is the snapshot's version (visibility key in
   `PaginatedCollectionV2`, lines 1541-1547); the page read retries on stamp change
   (lines ~1199-1204), which is byte-level consistency, not isolation.
3. Edge / link traversal. A vertex's edges live in the shared link-bag B-tree, read under the
   same snapshot via `EdgeSnapshotKey` / `EdgeVisibilityKey` (SharedLinkBagBTree.java:664).
   Edges added or removed by other transactions after the horizon are not traversed.

Because all three use the reading transaction's atomic operation, an index-seeded,
edge-traversing query is internally consistent: snapshot RIDs, snapshot bodies, snapshot
edges. The query "follows" later writes only when (a) it is the same transaction that made
them (own-write visibility — note `GetValueFromIndexEntryStep` lets negative/uncommitted
collection ids pass, line 73-74), or (b) a new transaction with a fresh horizon is started.

## What is already covered by tests

Index-path snapshot isolation, deterministic same-thread simulation:
`core/.../internal/core/tx/SnapshotIsolationIndexesGetTest` (no-phantom insert, no-visibility
update, ABA update, plain-RID-after-update for UNIQUE and NOTUNIQUE) plus the family
`SnapshotIsolationIndexes{Unique,NotUnique}Test`, `…Between`, `…MajorMinor`,
`…SingleSidedRange`, `…Stream`, `…NullKey`, `…Size`, `…Rebuild`, `…ConcurrentDelete`.

Index-path under real threads: `SnapshotIsolationIndexesConcurrentReadWriteTest`
(`unique_concurrentReadersAndWriters_noPhantoms`,
`notUnique_concurrentReadersAndWriters_noPhantoms`,
`unique_concurrentUpdatesSameKey_readersAlwaysSeeConsistentValue`,
`notUnique_concurrentInsertSameKey_readersAlwaysSeeMonotonicCount`).

Edge / link-bag snapshot isolation:
`core/.../storage/index/edgebtree/btree/SharedLinkBagBTree{PutSI,RemoveSI,SIReadPath}Test`,
`SharedLinkBagBTreeVisibilityTest`, and the storage-level `EdgeSnapshotLifecycleTest`,
`EdgeSnapshotIndexCleanupTest`, `EdgeVisibilityKeyTest`, `EdgeSnapshotKeyTest`.

Storage / B-tree visibility primitives: `IndexesSnapshotVisibilityFilterTest`,
`AbstractStorageSnapshotIndexQueryTest`, `BTreeGetVisibleTest`, `VisibilityKeyTest`,
`SnapshotKeyVisibilityKeyTest`, `SnapshotMarkerRIDTest`, `IndexSnapshotVersionComparatorTest`.

Long-snapshot operational pressure: `StaleTransactionMonitor` tracks snapshot-index size and
low-water-mark lag (`StaleTransactionMonitorTest`, `…IT`).

## Scenarios not surfaced by tests — most likely to be misread

These are the gaps worth a deliberate decision. None implies a defect; each is a place where
"obvious" expectations and the actual snapshot semantics diverge, and where no test pins the
behavior end-to-end.

1. Index lookup plus multi-hop edge traversal in one YQL / MATCH query, under a snapshot,
   while another transaction adds or rewires edges. The existing SI tests exercise either the
   low-level `index.getRids(...)` API or a single-table `SELECT … WHERE key = ?`. None drives
   a `MATCH`-with-edge-expansion (or `SELECT … expand(out())`) through the SQL executor while a
   concurrent transaction mutates the traversed edges. This is exactly the reported shape, and
   it is the natural home for a regression test if we decide the behavior needs locking down.

2. Cluster scan visibility. The SI suite is index-centric. Whether a non-indexed
   `SELECT FROM Class` (`FetchFromClassExecutionStep` / cluster iterator) is equally
   snapshot-filtered for records another transaction inserts mid-scan is not asserted by any SI
   test found. The `PaginatedCollectionV2` visibility keys suggest the storage layer filters
   here too, but this should be confirmed by reading the cluster-scan read path (and ideally
   pinned by a test) before relying on it.

3. Session L1 cache vs snapshot horizon skew. The L1 cache is session-scoped; the snapshot is
   transaction-scoped. Within one long-lived session that runs several begin/commit cycles, a
   record loaded and cached during an earlier transaction could be served by
   `localCache.findRecord` in a later transaction. Whether a record cached before a write is
   correctly refreshed against the new transaction's horizon (rather than returning the older
   cached instance) is subtle and not covered by an SI-named test. Candidate for a focused test
   if multi-transaction sessions are common in production.

4. Same-transaction own-write visibility for edges through the query path. Index own-write
   visibility is implied by `GetValueFromIndexEntryStep`'s negative-collection-id allowance, but
   no test found inserts an edge and then, in the same transaction, runs an index/MATCH query
   and asserts the just-added (uncommitted) edge is or is not traversed. Worth deciding what the
   intended contract is and pinning it.

5. Long-running reader back-pressure. A snapshot read transaction held open during heavy writes
   pins the low-water-mark and grows the snapshot index (`StaleTransactionMonitor`). This is an
   operational footgun for "open a big report query, leave it running" patterns, not a
   correctness bug, but it is the kind of thing that gets misattributed to a leak.

## Open question to resolve before any code change

Where exactly the reader's snapshot horizon is captured (transaction begin vs first read vs
atomic-operation start) was not pinned to a single line in this pass — the deterministic tests
prove the horizon is fixed by the time the snapshot transaction begins and held until
commit/rollback, but the precise capture instruction (and whether a read-only transaction that
never issues a write still establishes a stable horizon at begin) should be confirmed against
the atomic-operation setup before we reason about edge cases like deferred-first-read.

## References

- core/src/main/java/com/jetbrains/youtrackdb/internal/core/tx/FrontendTransactionImpl.java
- core/src/main/java/com/jetbrains/youtrackdb/internal/core/tx/FrontendTransactionNoTx.java
- core/src/main/java/com/jetbrains/youtrackdb/internal/core/db/DatabaseSessionEmbedded.java
- core/src/main/java/com/jetbrains/youtrackdb/internal/core/sql/executor/FetchFromIndexStep.java
- core/src/main/java/com/jetbrains/youtrackdb/internal/core/sql/executor/GetValueFromIndexEntryStep.java
- core/src/main/java/com/jetbrains/youtrackdb/internal/core/index/IndexOneValue.java
- core/src/main/java/com/jetbrains/youtrackdb/internal/core/storage/collection/v2/PaginatedCollectionV2.java
- core/src/main/java/com/jetbrains/youtrackdb/internal/core/storage/ridbag/ridbagbtree/SharedLinkBagBTree.java
- core/src/test/java/com/jetbrains/youtrackdb/internal/core/tx/SnapshotIsolationIndexesGetTest.java
- core/src/test/java/com/jetbrains/youtrackdb/internal/core/tx/SnapshotIsolationIndexesConcurrentReadWriteTest.java
