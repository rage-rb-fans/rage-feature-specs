---
title: Adopt orphan pending-task WALs in running workers
tier: multi
---

# Adopt orphan pending-task WALs in running workers

## Motivation

After this feature ships, a task written by a process without a running server runs on a
running server without a restart. Such processes are a console, IRB, a user's Rake task or
script, and an out-of-process `DeadTask#retry`.

Today these processes only write the task to a WAL file. When the process exits, its WAL stays
on disk and no process holds it. Workers read such files only at boot, so the task waits for the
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
- **Adopt** — a running worker takes the lock on an orphan WAL, copies its records into its own
  WAL, schedules the tasks, and deletes the source file.
- **Adopter** — the running worker that adopts an orphan WAL. It only copies the WAL's records,
  schedules their tasks, and deletes the file. It does not enqueue new tasks.
- **Creator** — the process that creates a new WAL for its own tasks: a worker at boot or in
  rotation, or an out-of-server process on its first enqueue or `Rage::Deferred.dead_tasks`
  call. The creator, not the adopter, writes the tasks that its own code enqueues.
- **Boot recovery** — what a worker does with orphan WALs when the server starts. It takes them
  over, copies them into its own WAL, schedules their tasks, and deletes the copied files. This
  code exists today. Adoption does the same job on a timer while the server runs.

## Proposed behavior

A running worker looks for orphan WALs on a timer and adopts each one it can lock. The tasks
then run like tasks recovered at boot. No public API changes.
The scan interval is a constant, not a config key. Task 02's design chooses its value.

A process without a running server works as it does today. It can take over orphan WALs, and it
holds its WAL until it exits. The operating system then frees the lock, also after a crash. So a
task from an open console waits until the console closes, and a Rake task or script is covered
when it exits. An earlier release, after `DeadTask#retry` or after every enqueue, is not part of
this feature. It would need a way to reuse the released file, or a loop of 10,000 retries creates
10,000 files. It can be added later as a separate task that also updates the warning.

Existing code changes in four places:

- The warning after an out-of-process retry no longer says that a server restart is required.
- After a process locks a WAL, it checks that the file still exists at its path. Another process
  can delete the file between the open and the lock.
- A process creates a new WAL first and locks it second. Between the two steps, the file has no
  lock, so another worker's scan can adopt and delete it. The creator closes this gap and never
  writes to a deleted WAL.
- A process that takes over a WAL removes an unfinished last record before its first append.
  Boot recovery copies only the complete records of each WAL. The dead-task store already
  repairs its file this way (`repair_torn_tail`).

### Constraints

Each constraint below rules out a class of solutions.

- **Ownership.** The adopter takes the lock with `LOCK_EX | LOCK_NB` and skips a file it cannot
  lock. It never reads, appends to, or deletes a WAL that another process holds. Without this,
  the owner and the adopter write to one file with no coordination, and records are lost.
- **Deleting a WAL never loses a task of another process.** A process opens a WAL first and
  locks it second. Between the two steps, the adopter can finish adopting that WAL and delete it.
  The process then locks a deleted file and writes its tasks to it. So every process that locks
  a WAL checks after the lock that the path still leads to the same file, and skips the file if
  not. The adopter deletes the source before it releases the lock, or the check is not safe.
- **A new WAL is never adopted before its creator locks it.** The creator creates the file first
  and locks it second. Between the two steps, the adopter's scan sees an empty file with no
  lock, adopts it, and deletes it. The creator then locks the deleted file and writes its own
  tasks to it. If the creator is a worker, it still runs those tasks from memory, but they are
  lost if the worker stops before they finish, also on a graceful restart. If the creator is an
  out-of-server process, its tasks are lost at once. Today the creator also waits for the lock
  with a blocking `flock`, which freezes the creator's worker while the adopter holds the file.
- **Unfinished records are removed before a merge.** A writer killed during a write, or a
  worker that crashes in the middle of a copy, leaves an unfinished record at the end of a WAL.
  Today the next record written or copied after it joins it, fails its CRC, and is dropped at
  the next replay. So a process that takes over a WAL cuts it back to the end of its last
  complete record before its first append, and boot recovery and adoption copy only complete
  records. A WAL with no complete record becomes empty. Complete records, also ones with a bad
  CRC, stay as they are: replay already skips them.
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
  The Nil backend pays nothing.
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
- Changing which WALs an out-of-server process takes over. A process that creates the disk
  backend (the first enqueue or `Rage::Deferred.dead_tasks` call) still locks every orphan WAL
  it finds. Their tasks wait until that process exits.
- Other repairs to pending-task storage: short writes, appends after a failed write, a failed
  timer `fsync`, and the source cleanup in boot recovery and rotation.
- A new telemetry span, a new public method, or a change to the storage format or version.
- Running tasks when no server is running. They still wait for the next server start.
- Keeping the tasks of a killed out-of-server process. Such a process has no `fsync` timer, so
  a plain enqueue stays in Ruby's write buffer until the process exits normally. `kill -9` or an
  out-of-memory kill drops it. `DeadTask#retry` flushes the WAL, so a retried task is kept.

## Acceptance criteria

- [ ] AC-01: When an out-of-server process enqueues a task or retries a dead task and then exits
  normally, a running server runs the task without a restart.
- [ ] AC-02: While another process holds a WAL's lock, the adopter does not read, append
  to, or delete that WAL.
- [ ] AC-03: If the adopter crashes at any step of an adoption, every adopted task is
  still in at least one WAL and runs after a restart, possibly twice. A record cut off by the
  crash damages no other record, including records written after the restart.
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
- [ ] AC-11: After an out-of-process retry, the warning says that a running server can pick up
  the task after this process exits, instead of "server restart is required". The warning does
  not promise that the task runs: middleware can suppress the enqueue, and no server may run.
- [ ] AC-12: If a process opens a WAL while a running worker adopts and deletes that WAL, the
  tasks that the process then enqueues are not written to the deleted file and are not lost.
- [ ] AC-13: If a process takes over a WAL that ends with an unfinished record, the record is
  removed before the process appends. The WAL's complete records and every later record stay
  recoverable.
- [ ] AC-14: If boot recovery copies a WAL that ends with an unfinished record, only its complete
  records are copied, and every record copied or written after them stays recoverable.
- [ ] AC-15: If the adopter scans while a creator creates a WAL, the adopter does not adopt or
  delete that WAL before the creator holds its lock, and the creator does not freeze its worker
  while it waits for the lock.

## Tasks

- [ ] 01 — Unfinished records are removed before a merge: a process that takes over a WAL cuts
  it back to its last complete record before its first append, and boot recovery copies only
  complete records. Leaves task 02 a safe way to take over and copy WALs.
- [ ] 02 — Running workers adopt orphan WALs on a timer, schedule their tasks, and delete the
  source after the copy is durable. After a process locks a WAL, it checks that the file still
  exists, and the retry warning changes. Leaves tasks from out-of-server processes running
  without a restart.
- [ ] 03 — Bug: the adopter can adopt and delete a new WAL before its creator locks it. The
  creator takes the lock without blocking and never writes to a deleted WAL. Leaves no window in
  which the adopter takes a WAL that its creator is about to use.

Build task 01 before task 02, and task 03 right after task 02.

## Decisions

- [ADR-001 — Discover orphan WALs by a periodic scan in running workers](adr/001-periodic-scan-in-workers.md)

## References

- [Rage issue #369](https://github.com/rage-rb/rage/issues/369) — deferred periodic adoption. The
  maintainer has since confirmed this feature.
- Rage implementation PR:
