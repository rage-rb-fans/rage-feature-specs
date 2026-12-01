---
title: Adopt orphan pending-task WALs in running workers
tier: multi
---

# Adopt orphan pending-task WALs in running workers

## Motivation

After this feature ships, a task written by a process without a running server runs on a
running server without a restart. Such processes are a console, IRB, a user's Rake task or
script, and an out-of-process `DeadTask#retry`.

Today these processes only write the task to a WAL file. `Queue#schedule` does nothing when
Iodine is not running. Workers read other WAL files only at boot, so the task waits for the
next server restart. After an out-of-process retry, Rage prints "server restart is required".

## Terms

- **WAL** — a pending-task storage file of the disk backend: a file in the storage directory
  whose name starts with the backend prefix and the current storage version.
- **Owner** — the process that holds the exclusive `flock` on a WAL. The owner can be a worker
  or a process without a running server.
- **Orphan WAL** — a WAL that no process holds the lock on. Only the lock decides this, not
  whether the writer process is still alive.
- **Out-of-server process** — a process that writes tasks while `Iodine.running?` is false:
  a console, IRB, a Rake task, a script. The server's master process before the fork is out of
  scope (see Non-goals).
- **Main WAL** — the WAL a process writes its own records to. It is the first orphan WAL the
  process locks when it creates the disk backend, or a new file. In a worker, boot recovery
  copies the other locked WALs into it.
- **Adopt** — a running worker takes the lock on an orphan WAL, copies its records into its own
  WAL, schedules the tasks, and deletes the source file.

## Proposed behavior

A running worker looks for orphan WALs on a timer and adopts each one it can lock. The tasks
then run like tasks recovered at boot. No public API changes.
The scan interval is a constant, not a config key. Task 02's design chooses its value.

Boot recovery keeps its trigger and its place in the worker's start. It changes in two ways: an
unfinished record at the end of a WAL no longer damages other records, and a source WAL is
deleted only after its copy is durable. Today, an unfinished record at the end of the worker's
main WAL joins the first record copied after it. That record fails its CRC and is dropped, and
its source file is deleted. Adoption depends on this fix, because boot recovery finishes an
adoption that a crash or a shutdown cut off.

The DLQ feature rejected a wider repair of pending-task WALs
([DLQ task 07](../deferred-dead-letter-queue/tasks/07-recoverable-pending-wal-appends.md)),
because the repair was outside that feature's scope. This feature needs a part of it: without
the fix, AC-03 cannot hold. Task 01 takes only that part of DLQ task 07.

Out-of-process retry no longer tells the operator that a server restart is required. The
warning says when a running server will pick up the task (see Q-01).

### Constraints

Each constraint below rules out a class of solutions.

- **Ownership.** The adopter takes the lock with `LOCK_EX | LOCK_NB` and skips a file it cannot
  lock. It never reads, appends to, or deletes a WAL that another process holds. Without this,
  the owner and the adopter write to one file with no coordination, and records are lost.
- **The writer must release its WAL before adoption can start.** Today an out-of-server
  process holds its WAL lock until it exits. The release point decides how soon the task runs
  (Q-01). The enqueue path in such a process has no reactor, so it must not depend on a timer
  or a fiber scheduler to release the file.
- **A writer never writes again to a WAL it has released.** The adopter deletes the source
  file after the copy. A writer that keeps its file descriptor and locks it again writes into a
  deleted file, and those tasks are lost.
- **Deleting a WAL never loses a task of another process.** A process opens a WAL first and
  locks it second. Between the two steps, a worker can finish adopting that WAL and delete it.
  The process then locks a deleted file, uses it as its main WAL, and its tasks are lost. Boot
  recovery has this race today. Adoption makes it possible while requests run, so it must be
  closed for every process that locks a WAL, not only for workers.
- **Adoption copies only complete records.** A writer killed during a write leaves an
  unfinished last line. If that line is copied into the worker's own WAL, the worker's next
  record joins it, fails its CRC, and is dropped at the next replay. That record belongs to the
  worker, not to the adopted file. Task 01 fixes the same defect in
  boot recovery.
- **At-least-once, never zero times.** The adopter writes the records into its own WAL, makes
  them durable, and deletes the source last. A crash between the steps leaves the tasks in both
  files, so they can run twice. A crash must never leave a task in neither file. No
  exactly-once transfer or execution.
- **Adopted tasks keep their task IDs and their run time.** The source file can hold `rem`
  records for the same IDs, and replay keeps the newest entry for each ID. A delayed task runs
  at its original `publish_at`.
- **The worker's storage state stays correct.** The immediate and delayed task counts include
  the adopted tasks, and the size limit grows when copied data fills most of the file, as boot
  recovery does. Adoption and rotation both copy records and yield, so they must not write to a
  WAL file that the other one replaced or closed. Without correct counts, the WAL never rotates
  and grows without limit.
- **Requests keep running during adoption.** The timer callback runs on the root fiber, so the
  adoption work runs in a scheduled fiber and rescues its own errors. The copy reads in bounded
  chunks and yields between batches. A failed adoption leaves the source file for a later scan
  or the next boot.
- **Blocking cost stays on rare paths.** Each scan costs one directory listing and one
  non-blocking `flock` per candidate file. Reading the source and the `fsync` of the WAL and its
  directory before the delete block the worker. They happen only when an orphan WAL exists.
  An app that never writes outside the server pays only the directory listing. The Nil backend
  pays nothing.
- **Shutdown.** No adoption starts once `Iodine.stopping?` is true. An adoption that shutdown
  cuts off leaves the source file in place, and boot recovery takes it.
- **One bad task does not stop the others.** A task that fails to load (a removed class, a
  `Marshal` error, `TypeError`) is logged and skipped like at boot.
- **The queue decides when work runs.** The backend finds and copies adopted tasks. The queue
  schedules them. A new backend method is Disk-specific in meaning, so it is optional in the
  backend contract, and its caller checks `respond_to?`.

## Non-goals

- Exactly-once transfer or execution of adopted tasks.
- Running tasks inside the out-of-server process.
- A separate adopter process, an external service, file-system event watchers (inotify,
  kqueue), or a socket that a console uses to notify the server. ADR-001 has the reasons.
- Enqueue in the server's master process before the fork.
- Keeping out-of-server processes away from orphan WALs. A process that creates the disk
  backend (the first enqueue or `Rage::Deferred.dead_tasks` call) still locks every orphan WAL
  it finds. Their tasks wait until that process releases them.
- Other repairs to pending-task storage: short writes, appends after a failed write, a failed
  timer `fsync`, and the source cleanup in rotation.
- A new telemetry span, a new public method, or a change to the storage format or version.
- Running tasks when no server is running. They still wait for the next server start.

## Open questions

- Q-01: When does an out-of-server process release its WAL for adoption? Options:
  (A) only at process exit; a task enqueued in an open console waits until the console closes.
  (B) at process exit and after the backend flush that `DeadTask#retry` already calls; plain
  enqueue in an open console still waits until exit.
  (C) after every enqueue; this needs a new file per release, so a Rake loop of 10,000 enqueues
  must not create 10,000 files.
  Decides: engineer. Recommendation: B. It covers the case this feature starts from
  (out-of-process retry) with no cost on plain enqueue, and Rake tasks and scripts are covered
  by exit. Long-running work that enqueues tasks has a supported home in `Rage::Daemon`, which
  runs inside a worker. With B or C, the release work is a separate task, and a release frees
  every WAL the process locked.

## Acceptance criteria

- [ ] AC-01: When an out-of-server process enqueues a task or retries a dead task and releases
  its WAL, a running server runs the task without a restart.
- [ ] AC-02: While any process holds a WAL's lock, no other process reads, appends to, or
  deletes that WAL.
- [ ] AC-03: If the adopting worker crashes at any step of an adoption, every adopted task is
  still in at least one WAL and runs after a restart, possibly twice.
- [ ] AC-04: If an orphan WAL ends with an unfinished record, its complete records are adopted,
  and the worker's own later records stay recoverable.
- [ ] AC-05: An adopted delayed task runs at its original time. A task that the source WAL
  already marked as removed does not run.
- [ ] AC-06: While a worker adopts a large WAL, the worker keeps serving requests.
- [ ] AC-07: After many adoptions, the worker's WAL still rotates when it is over the size limit.
- [ ] AC-08: If an adopted task fails to load, Rage logs it, and the other tasks in the file run.
- [ ] AC-09: When no orphan WAL exists, a scan reads no WAL file. With the Nil backend, no scan
  runs.
- [ ] AC-10: After Iodine starts stopping, no adoption starts. An adoption cut off by shutdown
  leaves its source WAL, and the next boot recovers it.
- [ ] AC-11: After an out-of-process retry, the warning tells the operator when a running
  server picks up the task, instead of "server restart is required".
- [ ] AC-12: If a worker or an out-of-server process takes over a main WAL that ends with an
  unfinished record, the WAL's complete records and every record that reaches the disk after
  the takeover stay recoverable.
- [ ] AC-13: If a WAL that boot recovery copies ends with an unfinished record, its complete
  records are recovered, and every record copied or written after them stays recoverable.
- [ ] AC-14: If making the copied records durable fails during boot recovery, the source WAL
  stays in the storage directory.
- [ ] AC-15: If a process opens a WAL while a worker deletes that WAL after copying it, the
  tasks that the process then enqueues are not written to the deleted file and are not lost.

## Tasks

- [ ] 01 — Unfinished records no longer damage other records: a process cuts its main WAL back
  to the last complete record before the first append. Boot recovery copies only complete
  records, and deletes a source only after the main WAL and its directory are synced. A process
  never uses a deleted WAL as its main WAL. Leaves task 02 one safe copy-and-delete path to use.
- [ ] 02 — Running workers adopt orphan WALs on a timer, schedule their tasks, and delete the
  source after the copy is durable; the retry warning changes. Leaves tasks from out-of-server
  processes running without a restart.

Build task 01 before task 02.

## Decisions

- [ADR-001 — Discover orphan WALs by a periodic scan in running workers](adr/001-periodic-scan-in-workers.md)

When task 02 is done, DLQ [ADR-002](../deferred-dead-letter-queue/adr/002-dead-task-retry-lifecycle.md)
no longer defers Option D. Task 02's `task:close` patches that ADR.

## References

- Origin: [Dead letter queue for deferred tasks](../deferred-dead-letter-queue/spec.md) — the
  non-goal on adopting WAL files from consoles and Rake processes, and REQ-16.
- [DLQ ADR-002, Option D](../deferred-dead-letter-queue/adr/002-dead-task-retry-lifecycle.md)
- [Rage issue #369](https://github.com/rage-rb/rage/issues/369) — deferred periodic adoption. The
  maintainer has since confirmed this feature.
- Rage implementation PR:
