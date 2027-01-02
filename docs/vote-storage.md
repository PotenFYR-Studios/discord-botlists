# Multi-writer vote storage

## Current guarantees

Run one owner for each JSON file. Route all reads, votes and claims to that owner and share one FileVoteStore object in one SDK module. Stop accepting work, drain pending ledger operations and call flush() before shutdown. Surface flush errors and retain the in-memory state for retry. An abrupt stop can lose updates since the last flush, including successful claims. A temporary file alone does not establish a committed update.

VoteStore exposes separate get, set and all operations. Two readers can both approve the same claim before either writes. Each FileVoteStore caches the entire file, so even sequential flushes from independent owners can discard unrelated voters. Locking the rename or using unique temporary names still permits stale snapshots. A time-based lock can expire while its owner is paused. The current API provides no transaction boundary or durable acknowledgement for this operation.

## Proposed opt-in transactional backend

Keep the existing JSON backend and API for single writers. Add an optional store operation that takes a user ID and a synchronous function from the current record (possibly absent) to a result and optional replacement record. Have record() and claim() use this operation when available. Compute the latest vote from that one snapshot, including the list filter, expiry and shared claimedUpTo watermark. Keep the callback free of external effects. Preserve the existing queue for legacy stores.

For independent processes on one machine, use a separate SQLite database on local disk with a voters table keyed by user ID (TEXT PRIMARY KEY) and a non-null JSON record. Enable WAL and synchronous FULL on each writer connection. Read get() and all() from committed database snapshots. Route every mutation through the transactional backend. Do not mix in stale whole-record writes.

1. Begin an immediate write transaction before reading, including for a user's first vote. On contention use a bounded busy timeout and return an error on exhaustion.
2. Read the row and apply the ledger operation. Upsert any replacement in that transaction. A rejected claim leaves the row unchanged.
3. Commit before returning success. Roll back on failure. On ambiguous commit status reopen and reconcile by durable operation ID before retrying. Never blindly replay a vote increment.
4. For retryable deliveries, persist a stable source event ID with a unique constraint and its result in the same transaction. The current vote input does not guarantee such an ID. Without one, duplicate deliveries may count twice.
5. For recoverable payouts, insert an outbox entry keyed by user and consumed vote timestamp in the claim transaction. A worker retries pending entries with that idempotency key. The payout provider must deduplicate retries. The existing boolean claim alone cannot guarantee exactly-once external payment.

After a crash, let SQLite recover its journal before serving requests. Keep database and journal files together. Stop on corruption or I/O failure and restore from a verified backup if recovery fails. Never silently replace unreadable data with an empty database.

## Migration and acceptance checks

Stop and drain the sole JSON writer, flush, and back up the original. Import into a new empty database in one transaction. Reject malformed records and duplicate user IDs. Compare every record, including list counts, timestamps, days and claim watermarks, before switching all writers together. Leave the original untouched. After new writes, rollback requires a reconciled export to a new file.

Before enabling the backend, run these checks with separate processes and connections.

- Race weighted votes for one new user and for different users. Verify totals, days and list counts after reopening. Race claims for a single timestamp and require one success.
- Kill a writer before commit and after commit before acknowledgement. Verify rollback or persistence respectively, then retry the same event ID and check for one increment and one payout entry.
- Hold a write lock past timeout, simulate a failed write and open a corrupt copy. Require explicit errors, no false success and no replacement of existing data. Verify a subsequent healthy writer can proceed.
