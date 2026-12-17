# DDIA chapter 8: Transactions—answers

Answers to [questions.md](questions.md). Try the questions first.

### 1. ACID and the odd one out
Atomicity, consistency, isolation, durability. Atomicity, isolation and durability are guarantees the database provides. Consistency means the data satisfies application-specific invariants (for example, debits equal credits). The database can't know those invariants; it only helps through atomicity and isolation, so keeping data consistent is ultimately the application's job.

### 2. Two meanings of atomicity
In concurrent programming, an atomic operation can't be observed half-finished by another thread, which is about concurrency. In ACID, atomicity is about faults: if a transaction with several writes can't complete, all of its writes are discarded, so it can be safely retried. "Abortability" would be a more precise name. The concurrency meaning is covered by isolation instead.

### 3. Dirty reads and dirty writes
A dirty read is seeing another transaction's uncommitted data. A dirty write is overwriting another transaction's uncommitted data. Read committed prevents dirty writes with row-level write locks held until commit. It prevents dirty reads by keeping the old committed value and returning that to readers until the writing transaction commits, so readers don't have to wait on locks.

### 4. The missing $100
Read skew (a non-repeatable read): the user read one account before the transfer and the other after it. Snapshot isolation prevents it, because each transaction reads from a consistent snapshot as of its start. It matters most for long reads such as backups, analytics queries and integrity checks.

### 5. MVCC visibility
Each write creates a new version tagged with the transaction ID that created it; deletes mark a version with the ID that deleted it. A transaction sees a version only if its creator had committed when the reading transaction started, and it isn't deleted by a transaction that had committed by then. Writes from transactions that were in progress, aborted, or started later are ignored. Garbage collection removes versions no one can see anymore.

### 6. Lost update
A lost update, caused by a concurrent read-modify-write cycle. Options include atomic write operations (`UPDATE ... SET value = value + 1`), explicit locking (`SELECT ... FOR UPDATE`), automatic lost-update detection by the database (aborting and retrying), and compare-and-set (update only if the value is still what was read). In replicated systems, commutative operations (such as increments) can be applied in any order on different replicas and merged; otherwise, concurrent writes can be kept as siblings and resolved by the application. Last write wins is prone to lost updates.

### 7. Write skew
Alice and Bob are both on call and both feel unwell. Each transaction checks that at least two doctors are on call, sees two, and takes its own doctor off call. Both commit, and no one is on call. The transactions read the same data but update different rows, so there is no write-write conflict for snapshot isolation to detect: each sees a consistent snapshot that is valid on its own. Unlike a lost update, atomic operations and automatic detection don't help, because the invariant spans several rows. Fixes are true serializable isolation, database constraints where possible, or explicitly locking the rows the decision depends on (`SELECT ... FOR UPDATE`).

### 8. Phantoms
A phantom is when a write in one transaction changes the result of a search query in another, typically by inserting a row that matches the query (for example, booking a meeting room for an overlapping time). `SELECT ... FOR UPDATE` can't lock rows that don't exist yet. Materializing conflicts means creating rows up front (such as one row per room per time slot) so there is something concrete to lock. It's a last resort because it's error-prone and leaks the concurrency-control mechanism into the application's data model; serializable isolation is usually preferable.

### 9. Three roads to serializability
- **Actual serial execution:** run transactions one at a time on a single thread, often as stored procedures. It's simple and avoids coordination overhead, but throughput is limited to one CPU core, data should fit in memory, transactions must be short, and cross-partition transactions are expensive.
- **Two-phase locking (2PL):** readers and writers block each other, and locks are held until commit. It's pessimistic and gives strong guarantees, but performance and latency suffer, and deadlocks are frequent and cause aborts.
- **Serializable snapshot isolation (SSI):** optimistic; transactions run on snapshots without blocking, and the database detects stale reads and writes that affect earlier reads, aborting at commit if serializability would be violated. Reads don't block writes, so performance is good under low contention, but the abort rate rises under high contention, which favors short read-write transactions.

### 10. Lock types in 2PL
A shared lock is taken to read an object; many transactions can hold it at once. An exclusive lock is taken to write; it can't coexist with any other lock on that object. A transaction that reads then writes upgrades from shared to exclusive. A predicate lock applies to all objects matching a search condition, including ones that don't exist yet, which prevents phantoms. Predicate locks perform poorly because checking for matching locks is expensive, so most databases use index-range (next-key) locks instead: they lock a broader range of an index (for example, all bookings for a room, or all bookings in a time range). This over-approximates the predicate but is much cheaper to check. If no suitable index exists, the database can fall back to a shared lock on the whole table.
