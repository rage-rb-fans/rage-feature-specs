---
title: Adopt orphan pending-task WALs in running workers
tier: multi
---

# Adopt orphan pending-task WALs in running workers

## Motivation

After this feature ships, a task written by a process without a running server runs on a
running server without a restart. Such processes are a console, IRB, a user's Rake task or
script, and an out-of-process `DeadTask#retry`. By default, this works only in development. A
config option turns it on or off in any environment.

Today these processes only write the task to a WAL file. When the process exits, its WAL stays
on disk and no process holds it. Workers read such files only at boot, so the task waits until a
worker starts, usually at the next server restart. After an out-of-process retry, Rage prints
"server restart is required".

## Terms

- **WAL** — a pending-task storage file of the disk backend: a file in the storage directory
  whose name starts with the backend prefix and the current storage version.
- **Owner** — the process that holds the exclusive `flock` on a WAL. The owner can be a worker
  or a process without a running server.
- **Orphan WAL** — a WAL that no process holds the lock on. Only the lock decides this, not
  whether the writer process is still alive.
- **Orphaned task** — a task that is stored only in an orphan WAL, so no process is going to run
  it. The config key and its docs use this word, because users know tasks, not WALs.
- **Unfinished record** — the bytes after the last newline of a WAL, left by a write that
  stopped halfway. A record is complete when it ends with a newline, also when its CRC is
  wrong.
- **Main WAL** — the WAL that a process holds and writes its own tasks to. The server has one
  main WAL per worker process, so a server with one worker has one main WAL. An out-of-server
  process has its own main WAL until it exits. A process gets its main WAL when it creates the
  disk backend. It keeps the first orphan WAL it locks as its main WAL, or it creates a new WAL
  if it locks none. Rotation replaces a worker's main WAL with a new one. Only the lock decides
  whether a file is an orphan WAL or a main WAL, so the same file can be an orphan WAL first and
  a main WAL later.
- **Out-of-server process** — a process that writes tasks while `Iodine.running?` is false:
  a console, IRB, a Rake task, a script. The server's master process before the fork is out of
  scope (see Non-goals).
- **Adopt** — a running worker takes the lock on an orphan WAL, copies its records into its main
  WAL, schedules the tasks, and deletes the source file.
- **Adopter** — the running worker that adopts an orphan WAL. It only copies the WAL's records,
  schedules their tasks, and deletes the file. It does not enqueue new tasks.
- **Creator** — the process that creates a new WAL for its own tasks: a worker at boot or in
  rotation, or an out-of-server process on its first enqueue or `Rage::Deferred.dead_tasks`
  call. The creator, not the adopter, writes the tasks that its own code enqueues.
- **Boot recovery** — what a worker does with orphan WALs when its process starts. A worker
  process starts when the server starts, and when Iodine starts a new worker after a worker
  crashed. In this spec, "at boot" means this moment. The worker takes the orphan WALs over, keeps
  one as its main WAL, copies the others into it, schedules their tasks, and deletes the copied
  files. This code exists today. Adoption does the same job on a timer while the worker runs.

## Proposed behavior

A running worker looks for orphan WALs on a timer and adopts each one it can lock. The tasks
then run like tasks recovered at boot.
The scan interval is a constant, not a config key. Task 02's design chooses its value.

The config key `config.deferred.adopt_orphaned_tasks` turns adoption on or off. If the app does
not set it, adoption is on in development and off in every other environment. The option controls
only the scan in running workers. Boot recovery works the same with both values, so with adoption
off, a task from an out-of-server process waits until a worker starts, as it does today. The
option is the only public API change.

In development, app classes load only when they are used, so a server can run without
`Rage::Deferred`, and then no scan runs. Today Rage loads `Rage::Deferred` at boot in development
if the app sets `config.deferred.backend` or `config.deferred.backpressure`, or if the default
storage directory already has a deferred file. Turning adoption on in the config does the same
in every environment, so the scan starts with the server. If the app relies on the default, one
gap stays (see Non-goals).

A process without a running server works as it does today. It can take over orphan WALs, and it
holds its WAL until it exits. The operating system then frees the lock, also after a crash. So a
task from an open console waits until the console closes, and a Rake task or script is covered
when it exits. An earlier release, after `DeadTask#retry` or after every enqueue, is not part of
this feature. It would need a way to reuse the released file, or a loop of 10,000 retries creates
10,000 files. It can be added later as a separate task that also updates the warning.

Existing code changes in three places:

- When adoption is on, the warning after an out-of-process retry no longer says that a server
  restart is required. When adoption is off, the warning stays as it is today.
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
- **A new WAL is never adopted before its creator locks it.** The creator creates the file first
  and locks it second. Between the two steps, the adopter's scan sees an empty file with no
  lock, adopts it, and deletes it. The creator then locks the deleted file and writes its own
  tasks to it. If the creator is a worker, it still runs those tasks from memory, but they are
  lost if the worker stops before they finish, also on a graceful restart. If the creator is an
  out-of-server process, its tasks are lost at once. Today the creator also waits for the lock
  with a blocking `flock`, which freezes the creator's worker while the adopter holds the file.
  In rotation, the worker has no main WAL between the moment it takes the old file away and the
  moment the new one is in place. The fix must not let other fibers run in that window, for
  example by waiting for the lock with `sleep`. Otherwise their enqueues fail.
- **Unfinished records are removed before a merge.** A writer killed during a write, or a
  worker that crashes in the middle of a copy, leaves an unfinished record at the end of a WAL.
  Today the next record written or copied after it joins it, fails its CRC, and is dropped at
  the next replay. So a process that takes over a WAL cuts it back to the end of its last
  complete record before its first append, and boot recovery and adoption copy only complete
  records. A WAL with no complete record becomes empty. Complete records, also ones with a bad
  CRC, stay as they are: replay already skips them.
- **At-least-once, never zero times.** The adopter writes the records into its main WAL, makes
  them durable, and deletes the source last. A crash between the steps leaves the tasks in both
  files, so they can run twice. A crash must never leave a task in neither file. No
  exactly-once transfer or execution.
- **Adopted tasks keep their task IDs and their run time.** The source file can hold `rem`
  records for the same IDs, and replay keeps the newest entry for each ID. A delayed task runs
  at its original `publish_at`. If that time has already passed at adoption, the task runs at
  once. If many adopted tasks are overdue, they all start at the same time. Boot recovery does
  the same, and this feature does not limit it.
- **The worker's storage state stays correct.** The immediate and delayed task counts include
  the adopted tasks. Adoption does not raise the size limit. If the copy takes the WAL over the
  limit, the WAL rotates as usual. Rotation does not start while an adoption runs. An adoption
  may start while a rotation runs, because the rotation puts the new WAL in place first. The
  rotation may then raise the size limit. The adopter counts the adopted tasks only after the
  copy is durable, so a failed attempt does not change the counts. Without correct counts, the
  WAL never rotates and grows without limit.
- **Requests keep running during adoption.** The timer callback runs on the root fiber, so the
  adoption work runs in a scheduled fiber and rescues its own errors. The copy reads in bounded
  chunks and yields between batches.
- **A failed adoption does not repeat on every scan.** A failure can come back every time, for
  example on a full disk. The adopter logs the error, keeps the source WAL open and locked, and
  tries it again itself after a pause. The pause grows after each failure, up to a cap of
  minutes, not hours. Task 02's design chooses the values. While the adopter holds the lock,
  other adopters skip the file. If the adopter exits first, the file is an orphan WAL again, and
  another adopter or boot recovery takes it. The records that a failed attempt already copied
  stay in the adopter's main WAL. They have the same task IDs as the source, so replay runs each
  task once. The adopter never truncates its main WAL, because other fibers append to it between
  batches.
- **Blocking cost stays on rare paths.** Each scan costs one directory listing and one
  non-blocking `flock` per candidate file. Reading the source and the `fsync` of the WAL and its
  directory before the delete block the worker. They happen only when an orphan WAL exists.
  The Nil backend pays nothing, and neither does a server with adoption off.
- **Shutdown.** No adoption starts once `Iodine.stopping?` is true. An adoption that shutdown
  cuts off leaves the source file in place, and boot recovery takes it.
- **One bad task does not stop the others.** A task that fails to load (a removed class, a
  `Marshal` error, `TypeError`) is logged and skipped. The adopter does not copy it into its main
  WAL, and it still deletes the source WAL after copying the other tasks.
- **The queue decides when work runs, and adoption stays inside the disk backend.** The backend
  finds and copies adopted tasks. The queue schedules them. A worker starts the backend once, and
  the backend passes it the tasks from boot recovery and from later adoptions in the same way. So
  the code outside the disk backend does not know about orphan WALs, the scan interval, or which
  worker scans, and another backend can find its tasks in its own way.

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
- A new telemetry span, a new public method other than the config option, or a change to the
  storage format or version.
- Running tasks when no server is running. They still wait for the next server start.
- Starting the scan in a development server that has not loaded `Rage::Deferred`, when the app
  relies on the default. This happens when an app uses deferred tasks for the first time: the
  server starts with no deferred file in storage, and then a console enqueues a task and exits.
  The task waits until the server uses `Rage::Deferred` or restarts. After that, storage has a
  file, so every later boot starts the scan. To close this gap, Rage would have to create a WAL at
  every development boot, also in apps that never use deferred tasks. In a Rails app, Rage does not
  check storage at boot, so after every server start the scan begins when the server first uses
  `Rage::Deferred`.
- Keeping the tasks of a killed out-of-server process. Such a process has no `fsync` timer, so
  a plain enqueue stays in Ruby's write buffer until the process exits normally. `kill -9` or an
  out-of-memory kill drops it. `DeadTask#retry` flushes the WAL, so a retried task is kept.
- Protecting a process that locks an orphan WAL just as an adopter deletes it. A process opens
  a WAL first and locks it second. The adopter can delete the file and release its lock between
  these two calls. The process then locks a file that no longer exists and writes its tasks to
  it, and those tasks are lost. The window is the time between two system calls, so the risk is
  accepted.

## Acceptance criteria

- [ ] AC-01: When an out-of-server process enqueues a task or retries a dead task and then exits
  normally, a running server with adoption on runs the task without a restart.
- [ ] AC-02: While another process holds a WAL's lock, the adopter does not read, append
  to, or delete that WAL.
- [ ] AC-03: If the adopter crashes at any step of an adoption, every adopted task is
  still in at least one WAL and runs after a restart, possibly twice. A record cut off by the
  crash damages no other record, including records written after the restart.
- [ ] AC-04: If an orphan WAL ends with an unfinished record, its complete records are adopted,
  and the worker's own later records stay recoverable.
- [ ] AC-05: An adopted delayed task runs at its original time, or at once if that time has
  already passed. A task that the source WAL already marked as removed does not run.
- [ ] AC-06: While a worker adopts a large WAL, the worker keeps serving requests.
- [ ] AC-07: After many adoptions, the worker's WAL still rotates when it is over the size limit.
- [ ] AC-08: If an adopted task fails to load, Rage logs it, and the other tasks in the file run.
- [ ] AC-09: When no orphan WAL exists, a scan reads no WAL file. With the Nil backend, no scan
  runs.
- [ ] AC-10: After Iodine starts stopping, no adoption starts. An adoption cut off by shutdown
  leaves its source WAL, and the next boot recovers it.
- [ ] AC-11: After an out-of-process retry with adoption on, the warning says that a running
  server can pick up the task after this process exits, instead of "server restart is required".
  The warning does not promise that the task runs: middleware can suppress the enqueue, and no
  server may run.
- [ ] AC-13: If a process takes over a WAL that ends with an unfinished record, the record is
  removed before the process appends. The WAL's complete records and every later record stay
  recoverable.
- [ ] AC-14: If boot recovery copies a WAL that ends with an unfinished record, only its complete
  records are copied, and every record copied or written after them stays recoverable.
- [ ] AC-15: If the adopter scans while a creator creates a WAL, the adopter does not adopt or
  delete that WAL before the creator holds its lock, and the creator does not freeze its worker
  while it waits for the lock.
- [ ] AC-16: If an adoption fails, no other adopter takes that WAL, and the adopter tries it
  again only after a pause that grows with each failure. The adopter's main WAL keeps every
  record that other fibers wrote during the failed attempt.
- [ ] AC-17: When adoption is off, no worker scans for orphan WALs, and boot recovery still takes
  them.
- [ ] AC-18: If the app does not set the option, adoption is on in development and off in every
  other environment.
- [ ] AC-19: If the app sets the option, its value applies in every environment.
- [ ] AC-20: After an out-of-process retry with adoption off, the warning says that a server
  restart is required.
- [ ] AC-21: If the app turns adoption on in its config, a development server starts the scan at
  boot, even when storage has no deferred file and no app code has used `Rage::Deferred`.

AC-12 is retired. It required a process to check that a WAL still exists after it locks the WAL.
That case is now a non-goal.

## Tasks

- [ ] [01 — Unfinished records are removed before a merge](tasks/01-cut-unfinished-records.md): a process that takes over a WAL cuts
  it back to its last complete record before its first append, and boot recovery copies only
  complete records. Leaves task 02 a safe way to take over and copy WALs.
- [ ] [02 — Running workers adopt orphan WALs](tasks/02-adopt-orphan-wals.md) on a timer, schedule their tasks, and delete the
  source after the copy is durable. The retry warning changes. Leaves tasks from out-of-server
  processes running without a restart.
- [ ] [04 — A config option turns adoption on or off](tasks/04-adoption-config-option.md). By default, adoption is on in development and
  off in every other environment. When it is off, the retry warning says again that a server
  restart is required. When the app turns it on, a development server loads `Rage::Deferred` at
  boot. Leaves each app a choice for each environment.
- [ ] 03 — Bug: the adopter can adopt and delete a new WAL before its creator locks it. The
  creator takes the lock without blocking and never writes to a deleted WAL. Leaves no window in
  which the adopter takes a WAL that its creator is about to use.

Build the tasks in the order of this list: 01, 02, 04, 03. All four tasks ship in one PR.

## Decisions

- [ADR-001 — Discover orphan WALs by a periodic scan in running workers](adr/001-periodic-scan-in-workers.md)
- [ADR-002 — One worker scans for orphan WALs](adr/002-one-worker-scans.md)
- [ADR-003 — A separate config key turns adoption on or off](adr/003-separate-config-key.md)

## References

- [Rage issue #369](https://github.com/rage-rb/rage/issues/369) — deferred periodic adoption. The
  maintainer has since confirmed this feature.
- Rage implementation PR:
