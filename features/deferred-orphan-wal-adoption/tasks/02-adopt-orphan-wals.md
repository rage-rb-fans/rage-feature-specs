---
status: ready-for-development
---

# Running workers adopt orphan WALs

## Goal

Today a task that a console, a Rake task, or a script writes waits until a worker starts,
usually at the next server restart. After this task, a running worker finds orphan WALs on a
timer and adopts them. For each orphan WAL (the source), the worker:

1. copies the tasks into its main WAL;
2. makes the copy durable;
3. deletes the source;
4. schedules the tasks.

So a task from such a process runs without a server restart. The warning after an
out-of-process retry stops saying that a restart is required.

## Context

On the default branch:

- Workers read other WALs only at boot. `TasksStorage#initialize` locks every orphan WAL it
  finds. `pending_tasks` (`lib/rage/deferred/backends/disk.rb:214`) copies the extra ones into
  the main WAL with `recover_tasks` (`disk.rb:362`). Then `Rage::Deferred.__load_tasks`
  (`lib/rage/deferred/deferred.rb:83`) schedules the replayed tasks with `Queue#schedule`.
  Adoption does the same job later, while the worker runs.
- One task that fails to load can stop the whole replay. `pending_tasks` skips a task that
  fails with `ArgumentError` or `NameError` (`disk.rb:263`). It does not rescue a `TypeError`
  from `Marshal.load`, so this error stops the replay. The dead-task store already rescues all
  three errors (`disk.rb:478`, `disk.rb:516`).
- `rotate_storage` (`disk.rb:316`) copies the delayed tasks into a new WAL. It deletes the old
  WAL one fsync interval later, and it assumes that the periodic `fsync` ran in between.
  `cleanup_storage` (`disk.rb:373`) closes the file first and unlinks it second.
- `remove` (`disk.rb:199`) starts a rotation when the WAL is over the size limit and no
  immediate task is waiting. A rotation pauses between its batches. Nothing stops another
  operation from writing to the WAL while a rotation runs.
- In a scheduled fiber on Ruby 3.x, a file write is not a direct system call. It goes through
  `Rage::FiberScheduler#io_write` (`lib/rage/fiber_scheduler.rb:78`). This method hands the
  bytes to Iodine's write queue (`write_async`) and always reports success. The write usually
  happens at once, but it can wait in the queue, and a write error never reaches Ruby.
- `Rage::Internal.pick_a_worker` (`lib/rage/internal.rb:76`) runs a block in one worker, chosen
  by a lock file. `Rage::Deferred::Scheduler` uses it. ADR-002 explains how it picks the
  worker.
- `DeadTask#retry` (`lib/rage/deferred/dead_task.rb:105`) warns "server restart is required"
  when no server runs.

Task 01 adds `TornTail#repair_torn_tail` to `TasksStorage`. It cuts a WAL back to the end of
its last complete record. This task uses it on each source WAL.

## Terms

- **Scan** — one run of the adoption timer. It retries the failed sources whose pause has
  passed, lists the storage directory, and adopts each orphan WAL it can lock.
- **Failed source** — an orphan WAL whose adoption raised. The adopter keeps it open and
  locked, and tries it again after the retry pause.
- **Retry pause** — the time a failed source waits before the next attempt. It doubles after
  each failure, up to a cap.

## Requirements

**Scan.**

Every 30 seconds, one worker per server scans. So a task from an out-of-server process waits at
most about 30 seconds after the process exits. Almost every scan finds nothing, so a scan must
cost almost nothing:

- The listing and the lock checks run in the timer callback, on the root fiber.
- A scheduled fiber starts only when the scan locked an orphan WAL or a failed source is due.
- A scan that finds nothing starts no fiber and no telemetry span.

A scan lists the WALs in the storage directory with the current prefix and storage version. It
skips the adopter's main WAL and its failed sources. For each other WAL, it opens the file and
tries `flock(LOCK_EX | LOCK_NB)`. If the lock fails, the WAL has an owner, so the scan closes
the file and does not read it.

Edge cases:

- A WAL that disappears between the listing and the open is skipped without a log line.
- A scan that finds a previous scan still running does nothing.
- With the Nil backend, no timer starts.
- After `Iodine.stopping?` becomes true, the timer starts no scan, and a running scan starts no
  new adoption.

**Adoption of one WAL.** The adopter holds the lock for the whole adoption, so no other process
takes the source in the meantime.

1. It cuts the source back to its last complete record (task 01).
2. It reads the source and keeps the newest entry for each task ID, as replay does. A `rem`
   record removes the task. A record with a bad CRC is skipped, and the count is logged as a
   warning.
3. It loads each kept task. A task that fails with `ArgumentError`, `NameError`, or `TypeError`
   is logged with its ID and skipped: it is not copied, and the other tasks go on.
4. It appends the `add` record of each loaded task to its main WAL, unchanged: same task ID,
   same `publish_at`, same payload.
5. It makes the main WAL durable.
6. It deletes the source.
7. It adds the tasks to its immediate count and its delayed tasks.
8. It passes the tasks to the caller's block. `Rage::Deferred` schedules each one with
   `Queue#schedule`, like a task replayed at boot. A delayed task runs at its `publish_at`, or
   at once if that time has passed.

Example: the source holds `add A`, `add B (publish_at 1765000000)`, `rem A`, and `add C` with
a payload whose class no longer exists. The adopter logs C, appends `add B` to its main WAL,
deletes the source, and calls the block with `[["B-id", context, 1765000000]]`.

While an adoption runs, a task removal does not start a rotation. The rotation starts at a
later removal. Without this rule, a rotation could delete the copied records together with the
old main WAL ("No rotation during an adoption" in Implementation constraints).

**Failures.**

**Raises before step 7** (a read, a write, the `fsync`, or the delete fails). Other fibers
keep writing to the main WAL during an adoption, so a failure can come in the middle:

1. The adopter appends the first batch of the source's records to its main WAL, then pauses.
2. A request fiber enqueues a task. The task's `add` record goes after the batch.
3. The adopter appends the next batch, and the write raises because the disk is full.

After such a raise, the adopter:

- logs the error;
- keeps the source open and locked;
- passes no tasks from the source to the block, and does not change its counts.

The records that the adopter already copied stay in its main WAL. They share task IDs with the
source, so replay runs each task once.

Why not truncate the main WAL back to where the adoption started? The cut would also remove the
record from step 2, and that task would be lost. Other fibers append to the main WAL between
batches, so the adopter never truncates it.

**Retry pause.** A failure such as a full disk can repeat on every attempt, so the adopter does
not retry at every scan. The same worker tries a failed source again at the first scan after
its pause. The pause is 60 seconds after the first failure and doubles after each failure, up
to 5 minutes: 60 s, 120 s, 240 s, then 300 s. A success forgets the failures. The worker keeps
the source locked during the pause, so other adopters skip it.

Why 60 seconds, two scan intervals, and not one? With a pause of one interval, the retry can
still come at the next scan:

1. A scan at time T adopts X. The attempt fails at T + 0.1 s, so X waits until T + 30.1 s.
2. The timer fires the next scan a little late, at T + 30.2 s.
3. The pause has passed, so this scan tries X again.

The failed source then repeats on every scan, which the feature spec forbids. With 60 seconds,
the next scan skips the source, also when the timer fires late.

**Opens or locks with an error** (other than a missing file or a held lock). The adopter has no
file to hold. It logs the error and gives the path the same retry pause, without a lock. After
the pause, the path is a new candidate again. A missing file or a lock held by another process
is then skipped and forgotten, like any other candidate.

**Stops halfway** (crash or shutdown):

1. The adopter copies the source's records into its main WAL and makes the copy durable.
2. The worker crashes or shuts down before it deletes the source.
3. The tasks are now in both files, so they can run twice. The next boot recovers either file.

Why are the tasks in both files in step 3? The adopter deletes the source only after the copy
is durable. This order means that a crash never leaves a task in neither file. A crash before
the delete leaves the tasks in both files. A crash after the delete leaves them in the main
WAL.

**Runs twice** on the same WAL: the second attempt copies the records again. Replay keeps one
entry per task ID, so the extra copies do no harm. The counts change only once, on the attempt
that succeeds.

**Scheduling raises** for one task: `Rage::Deferred` logs it and removes the task, as boot
replay does.

**Retry warning.** After `DeadTask#retry` outside a running server, the warning is:
`Dead task <id> was retried; a running server can pick up the task after this process exits.`

**Boot replay.** `pending_tasks` uses the same task loader as the adoption. So it now also
logs and skips a task that fails with `TypeError`, instead of stopping the replay ("One loader
for boot replay and adoption" in Implementation constraints).

The task does not:

- change how a creator locks a new WAL (task 03);
- release a WAL earlier in an out-of-server process;
- change `cleanup_storage` in rotation and boot recovery;
- add a config key, a telemetry span, a public method, or a storage format change;
- change the dead-task store.

## Design

**Backend method** (optional in the backend contract):

```ruby
# Rage::Deferred::Backends::Disk
# Take over the storage files that no process holds and move their tasks into this process's
# storage. Call it on any fiber. If there is work, start a scheduled fiber that does it and
# calls the block once with the moved tasks, in the `pending_tasks` format.
# @yieldparam tasks [Array<(String, Array, Integer, nil)>] task ID, context, publish_at
# @return [void]
def adopt_orphan_tasks(&block)
  @tasks_storage.adopt_orphans(&block)
end
```

The contract comment above the class gets one line: `adopt_orphan_tasks` — optional; takes
over storage that no process holds, keeps its tasks, and later yields them from its own fiber,
in the format `pending_tasks` returns. `Backends::Nil` does not change.

Why does the method take a block instead of returning the tasks? The adoption pauses between
batches, so it must run in a scheduled fiber. If the method returned the tasks, the caller
would have to start that fiber first, also for a scan with nothing to do. Only the backend
knows which files it holds, so only the backend can decide whether there is work. With a block,
it decides on the caller's fiber and starts a fiber only when there is work.

**`TasksStorage` changes** (`lib/rage/deferred/backends/disk.rb`):

- Constants: `ADOPTION_BATCH_SIZE = 100`, `ADOPTION_RETRY_PAUSE = 60`,
  `ADOPTION_MAX_RETRY_PAUSE = 300` (seconds).
- New state in `initialize`: `@adopting = false`, `@failed_sources = {}` (path →
  `{ file:, failures:, retry_at: }`; `file` is `nil` when the open or lock raised).
- `remove` starts a rotation only when `!@adopting` too. A rotation that the adoption held back
  starts at a later `remove`. Implementation constraints explain why.
- `pending_tasks` is split into two private helpers, shared with the adoption:
  - `live_entries(storage, pause:)` → `[Hash{task_id => entry}, corrupted_count]`. The body is
    the parse loop of `pending_tasks`. With `pause: true` it calls `Fiber.pause` after every
    `ADOPTION_BATCH_SIZE` lines. Boot calls it with `pause: false`, because it runs on the root
    fiber.
  - `load_entry(task_id, entry)` → `[task_id, task, publish_at, serialized_task]`, or `nil`
    after it logs `ArgumentError`, `NameError`, or `TypeError`.
  - `pending_tasks` keeps its warning text and its counting.

`adopt_orphans(&block)` (public, `# @private`). Steps 1 to 4 run on the caller's fiber, with
no yield. In the server, the caller is the timer callback on the root fiber.

1. Return if `@adopting`.
2. Due failed sources (`retry_at <=` now, monotonic clock): an entry with a `file` is taken as
   it is. An entry without a `file` is deleted from `@failed_sources`, and its path joins the
   new candidates.
3. New candidates: each path from `@storage_path.glob("#{@storage_prefix}-*")` that is not
   `@storage.path` and not in `@failed_sources`, plus the paths from step 2.
   `take_file(path, failures)` for each, where `failures` is 0 for a new path and the stored count
   for a path from step 2, so a repeated open error also doubles its pause:
   - `File.open(path, "r+b")`; `Errno::ENOENT` → skip.
   - `flock(LOCK_EX | LOCK_NB)` false → `close`, skip.
   - `file.stat.nlink.zero?` (its owner deleted it after the open) → `close`, skip.
   - another `SystemCallError` → log, record the path in `@failed_sources` with no `file`,
     `failures + 1`, and the next `retry_at`.

   A skip forgets the path. `@failed_sources` holds a `file` only while the adopter holds its
   lock.
4. Return if nothing was taken. Otherwise set `@adopting = true`.
5. `Fiber.schedule` a fiber that does the rest, with a `rescue` that logs and an `ensure` that
   sets `@adopting = false`:
   - for each taken file, stop if `Iodine.stopping?`; call `adopt_file(file)`. On success,
     delete the path from `@failed_sources` and keep the tasks. On `StandardError`: log
     `ERROR: Failed to adopt deferred tasks from <path>: (<class>) <message>`, keep the file in
     `@failed_sources`, increase `failures`, and set
     `retry_at = now + [ADOPTION_RETRY_PAUSE * 2**(failures - 1), ADOPTION_MAX_RETRY_PAUSE].min`;
   - call the block once with the kept tasks, unless there are none.

Shutdown can stop the fiber before it reaches every taken file:

1. A scan takes two orphan WALs, X and Y, and starts the fiber.
2. The fiber adopts X.
3. Iodine starts stopping.
4. Before Y, the fiber checks `Iodine.stopping?` and stops. Y stays open and locked.
5. The worker exits, so the operating system frees the lock on Y. The next boot recovery takes
   Y.

`adopt_file(file)` (private), the happy path:

1. `repair_torn_tail(file)` (task 01).
2. `entries, corrupted = live_entries(file.tap(&:rewind), pause: true)`; log the corrupted
   count as `pending_tasks` does.
3. For each slice of `ADOPTION_BATCH_SIZE` entries: `load_entry` each one; keep the loaded
   ones. Then `Fiber.blocking { write_to_storage(lines.join); @storage.flush }` and
   `Fiber.pause`.
4. `Fiber.blocking { sync! }` — `fsync` of the main WAL and its directory.
5. `File.unlink(file.path)`, then `file.close`. The unlink comes first, so no process can lock
   the file while it still has a name.
6. For each loaded task: a delayed one goes into `@delayed_tasks[task_id] = [serialized_task,
   publish_at]`, an immediate one adds 1 to `@immediate_tasks_in_queue`.
7. Return `[task_id, task, publish_at]` for each loaded task.

Steps 5 to 7 run with no yield between them. A raise in steps 1 to 5 leaves the counts as they
were.

**`Rage::Deferred` changes** (`lib/rage/deferred/deferred.rb`):

```ruby
ADOPTION_INTERVAL = 30_000 # ms
private_constant :ADOPTION_INTERVAL

# @private
def self.__start_adoption
  return unless __backend.respond_to?(:adopt_orphan_tasks)

  Rage::Internal.pick_a_worker(purpose: "deferred-adoption") do
    Iodine.run_every(ADOPTION_INTERVAL) { __scan_orphan_tasks }
  end
end

# @private
def self.__scan_orphan_tasks
  return if Iodine.stopping?

  __backend.adopt_orphan_tasks { |tasks| __schedule_stored_tasks(tasks) }
rescue => e
  puts "ERROR: Failed to scan for orphan deferred tasks: #{e.class} (#{e.message})"
end
```

The `glob` runs on the root fiber, inside the timer callback. If it raises and nothing rescues
the error, the error reaches only Iodine's log. So `__scan_orphan_tasks` rescues it and logs
it.

- `__schedule_stored_tasks(tasks)` is the loop body of `__load_tasks`, moved unchanged:
  compute `publish_in`, call `__queue.schedule`, and on a raise log and call
  `__backend.remove_task`. `__load_tasks` becomes
  `__schedule_stored_tasks(__backend.pending_tasks)`.
- `__initialize` calls `__start_adoption` after `__load_tasks`, so boot recovery holds its
  files before the first scan.

**Retry warning** (`lib/rage/deferred/dead_task.rb:105`): the new text from Requirements. The
YARD of `#retry` adds one sentence after "the new task does not run in this process": "A
running server can pick it up after this process exits." `CHANGELOG.md` gets one `[Deferred]`
entry under Unreleased.

**Interfaces the tests call:**

- `Rage::Deferred::Backends::Disk#adopt_orphan_tasks { |tasks| ... }` yields
  `Array<[String, Array, Integer|nil]>` once, from a fiber it schedules, or never. Tests stub
  `Fiber.schedule` to run its block at once, and stub `Fiber.pause`.
- `Rage::Deferred.__start_adoption`, `Rage::Deferred.__scan_orphan_tasks`.
- `Rage::Deferred::Backends::Disk.new(path:, prefix:, fsync_frequency:)`, `#add_task`,
  `#remove_task`, `#pending_tasks`: unchanged.
- `Rage::Deferred::DeadTask#retry`: unchanged signature.

**Contract calls:**

- `__start_adoption`: `Rage::Internal.pick_a_worker(purpose: "deferred-adoption")` once per
  worker start; in the chosen worker, `Iodine.run_every(30_000)` once. Nothing with the Nil
  backend.
- Each tick (`__scan_orphan_tasks`): `Iodine.stopping?` once; `__backend.adopt_orphan_tasks`
  once with a block, unless stopping.
- The block: `__queue.schedule(task_id, context, publish_in:)` once per task;
  `__backend.remove_task(task_id)` once for a task whose `schedule` raised.
- `adopt_orphans`: `Fiber.schedule` once when it took a file, never when it took none;
  `Iodine.stopping?` once before each taken file. A failed attempt calls nothing for that file
  after its raise.

**Reuses:** `Rage::Internal.pick_a_worker`; `TornTail#repair_torn_tail` (task 01);
`TasksStorage#write_to_storage` and `#sync!`; the parse and load code of `pending_tasks`, moved
into `live_entries` and `load_entry`; the loop body of `__load_tasks`, moved into
`__schedule_stored_tasks`; `Queue#schedule`.

**Blocking I/O:**

- Each scan (every 30 s, one worker, on the root fiber): one `glob` of the storage directory,
  and one `open`, one `flock(LOCK_NB)`, and one `close` per WAL that another process holds
  (about one per worker). These are direct system calls, so they cost the same in a fiber or
  outside one. Accepted: a few system calls on a small directory, as the feature spec allows.
- Each adoption (only when an orphan WAL exists): `fstat`, the tail cut of task 01, reading the
  source (through the scheduler, with `Fiber.pause` per batch), `Marshal.load` of each task
  (CPU, per batch), the batch writes and `flush` inside `Fiber.blocking`, one `fsync` of the
  main WAL and one of the directory (`sync!` inside `Fiber.blocking`), one `unlink`. Accepted:
  orphan WALs are rare, and the spec puts this cost on that path.
- A failed source repeats this cost at most once per retry pause (60 s to 5 min).
- No `Thread`, no blocking `flock`, no subprocess.

## Implementation constraints

Follows ADR-001 and ADR-002.

**Lock before any access.** Never read, write, or delete a WAL without the adopter's own
`LOCK_EX | LOCK_NB` lock on it. Without the lock, the owner and the adopter write to one file
with no coordination, and records are lost (the feature spec's Ownership constraint). The scan
skips the main WAL and the failed sources by path, because the adopter already holds them. Old
WALs that wait for `cleanup_storage` fail the lock, so the scan skips them too.

**Open a candidate with `"r+b"`, not `"a+b"`.** A candidate can disappear just before the open:

1. A scan lists the storage directory and sees WAL X.
2. The owner of X deletes it.
3. The scan opens X with `"a+b"`. This mode creates a missing file, so an empty X appears
   again.

With `"r+b"`, the open in step 3 fails with `Errno::ENOENT`, and the scan skips X.

**Write the copy and make it durable inside `Fiber.blocking`.** Without it, a full disk loses
the adopted tasks:

1. The disk is full. The adopter writes a batch to its main WAL from a scheduled fiber.
2. `io_write` puts the bytes into Iodine's write queue and reports success.
3. Iodine's write fails, and the error never reaches Ruby.
4. The adopter sees no error, so the copy looks durable. It deletes the source, and the tasks
   are in neither file.

Why does the adopter see no error in step 4? On Ruby 3.x, a write in a scheduled fiber goes
through `io_write`, which hides write errors (Context). Inside `Fiber.blocking`, `write`,
`flush`, and `fsync` are direct system calls, and they raise on error.

Why not wait one fsync interval before the delete, as `rotate_storage` does? Nothing checks
that the timer `fsync` ran or that it succeeded.

**Flush in the same `Fiber.blocking` block as the batch write.** Otherwise the batch can still
go through the queue that hides errors:

1. The adopter writes a small batch inside `Fiber.blocking`. Ruby keeps it in its write buffer.
2. The block ends, and the batch is still in the buffer.
3. Later, another fiber writes to the main WAL. Ruby sends the buffer, with the batch in it,
   through `write_async`.

So `@storage.flush` runs inside the same block as `write_to_storage`.

**`Fiber.pause` runs outside `Fiber.blocking`, between batches.**

**Delete the source before the counts change.** With the other order, one failed attempt counts
the tasks twice:

1. The adopter adds the tasks to its counts.
2. `File.unlink` raises, so the source becomes a failed source.
3. A later attempt succeeds and adds the same tasks to the counts again.

The immediate count then stays above zero after all tasks finish, so the WAL never rotates.
With the delete first, a raise in `unlink` leaves the counts as they were, and the retry counts
the tasks once.

**Unlink the source before closing it.** With close first, another process can lose its tasks:

1. The adopter closes the source. This frees the lock, but the file still has its name.
2. Another process opens and locks the file, as it does with any orphan WAL. It takes the file
   as its main WAL.
3. The adopter unlinks the file.
4. The other process writes its tasks to a file that has no name. No later boot can find those
   tasks.

Why can step 2 happen? The close frees the lock at once, but the name goes away only with the
unlink. Between the two calls, the file looks like any orphan WAL. With the unlink first, no
new open finds the file, so no process can lock it while it still has a name.

**No rotation during an adoption.** This is why `remove` checks `@adopting`:

1. The adopter appends the first batch of the source to its main WAL, then pauses. The batch
   takes the WAL over the size limit.
2. Another fiber removes a task. No immediate task is waiting, so `remove` starts a rotation.
3. The rotation replaces the main WAL with a new file and copies the delayed tasks it counts.
   The adopted tasks are not counted yet, because the adopter counts them only after the
   delete.
4. The adopter appends the rest to the new file, syncs it, and deletes the source.
5. One fsync interval later, the rotation deletes the old file, with the first batch in it.

The tasks of the first batch are then in no WAL.

Why not also stop a scan from adopting while a rotation runs? The other order is safe:

1. A task removal starts a rotation. The rotation puts the new main WAL in place at once.
2. The rotation copies its delayed tasks in batches and pauses between them.
3. During a pause, a scan starts an adoption. Every batch of the adoption goes to the new main
   WAL.
4. Later, the rotation deletes the old WAL. The old WAL holds no adopted record.

Why does step 3 write to the new WAL? The rotation has no yield between taking the old WAL away
and putting the new one in place. So when the adoption starts, the old WAL is already out of
use. The feature spec requires task 03 to keep this window free of yields.

One side effect is accepted. The rotation writes its copy with `adjust_size_limit: true`, so
the adopted bytes can make it raise the size limit. The WAL then rotates later than usual, and
the next rotation sets the limit back to the default.

**Size limit.** Adoption does not raise the size limit (`write_to_storage` without
`adjust_size_limit`), as the feature spec requires. If the copy takes the WAL over the limit,
the WAL rotates as usual. The only exception is an adoption during a rotation (above).

**Copy only the `add` records of loaded tasks, not the whole file.** A task that fails to load
must not be copied. The `rem` records of the source have no meaning in the main WAL.

**One loader for boot replay and adoption.** `pending_tasks` and the adoption load each task
with the same `load_entry`. So boot replay changes in one way: a task that fails with
`TypeError` is logged and skipped, where today the error stops the replay.

Why not give the adoption its own loader and leave boot replay as it is? Both read the same
record format, so two loaders would drift apart. The dead-task store already rescues the same
three errors (`disk.rb:478`, `disk.rb:516`). The change only turns an error that stops the
replay into a log line.

**Scan interval: 30 seconds.** Today a task from an out-of-server process waits for the next
restart, so a wait of up to 30 seconds is enough. The scan runs in every app with the Disk
backend, also in apps that never write tasks outside the server. So a shorter interval adds
cost that most apps get nothing for.

Why not 60 seconds? A scan costs one listing and a few failed `flock` calls, so 60 seconds saves
almost nothing, and the wait doubles.

**Constants, not config keys.** The scan interval (30 s) and the retry pause (60 s to 5 min) are
constants. The interval lives in `Rage::Deferred`, because the caller decides when work runs.
The retry pause lives in `TasksStorage`, because it belongs to a file that the backend holds.

Why not let every worker scan? With N workers, every scan would cost N times more, also when no
orphan WAL exists. ADR-002 explains this choice.

Why not start a fiber on every tick and scan inside it? A scan almost always finds nothing.
Every fiber that a timer starts is a `core.fiber.dispatch` span, so apps with a telemetry
handler would get about 2,900 empty spans per day per server. With this design, the span
appears only when a WAL is adopted. The span's docs already name deferred tasks, so they do not
change.

Why not start the timer inside `TasksStorage`? The queue layer decides when work runs, and an
out-of-server process creates the backend too.

Why not check that the path still names the locked file (an inode compare)? The `nlink` check
already covers the case that this compare would catch:

1. The scan opens WAL X while its owner still holds the lock.
2. The owner deletes X, then closes it, which frees the lock.
3. The scan locks X. X has no name now, so `nlink` is 0, and the scan skips it.

One case remains:

1. The owner of X closes it, which frees the lock. `cleanup_storage` does this before it
   unlinks the file.
2. The scan opens and locks X. X still has its name.
3. The owner unlinks X.
4. The adopter copies the records of X, which the owner has already copied into its own WAL.

An inode compare does not catch this case either, because X still has its name in step 2. The
fix is a `cleanup_storage` that unlinks first, and the feature spec leaves it out of scope. The
window is two system calls, and the result is a duplicate run, not a lost task.

## Acceptance criteria

- [ ] TC-01 (core, AC-01, AC-05) When an adoption finds an orphan WAL, `adopt_orphan_tasks`
  yields each live task with its task ID, context, and `publish_at`, the main WAL replays
  them, and the source WAL is gone. A task the source marked removed is not yielded.
- [ ] TC-02 (core, AC-01, AC-05) When a scan runs and the backend yields adopted tasks,
  `Queue#schedule` is called once per task, with `publish_in` = `publish_at` − now. When that
  time has passed, the value is zero or negative, and the queue runs the task at once.
- [ ] TC-03 (core, AC-02) While another process holds a WAL's lock, an adoption does not
  change, delete, or yield tasks from that WAL.
- [ ] TC-04 (core, AC-03, AC-16) If writing or syncing the copy raises, the source WAL stays in
  place and locked, no task from it is yielded, the counts do not change, and the main WAL
  still replays every record that other fibers wrote.
- [ ] TC-05 (core, AC-07) After an adoption, the WAL rotates when it is over the size limit and
  every adopted and own immediate task was removed.
- [ ] TC-06 (edge, AC-08) If an adopted task fails to load, it is logged and not yielded, the
  other tasks are yielded, and the source WAL is deleted.
- [ ] TC-07 (edge, AC-16) When a failed source fails again, the next attempt waits twice as
  long, up to 5 minutes. A scan before its pause has passed does not touch it. A path whose
  open failed, and whose file is gone after the pause, is forgotten.
- [ ] TC-08 (edge, AC-04) If an orphan WAL ends with an unfinished record, its complete records
  are adopted, and records added to the main WAL after the adoption replay.
- [ ] TC-09 (edge, AC-09) When no orphan WAL exists, a scan reads no WAL and starts no fiber.
  With the Nil backend, `__start_adoption` starts no timer.
- [ ] TC-10 (edge, AC-10) After `Iodine.stopping?` is true, the timer starts no scan, and a scan
  in progress adopts no further WAL.
- [ ] TC-11 (edge, AC-06) While a worker adopts a WAL with more records than one batch, other
  fibers run before the adoption ends.
- [ ] TC-12 (edge, AC-07) While an adoption runs, a task removal does not start a rotation.
- [ ] TC-13 (edge, AC-11) When `DeadTask#retry` runs outside a running server, the warning says
  that a running server can pick up the task after this process exits.
- [ ] TC-14 (edge) If a WAL disappears between the listing and the open, the adoption skips it
  without an error and creates no file.
- [ ] TC-15 (core, AC-01) With the Disk backend, `__start_adoption` calls
  `Rage::Internal.pick_a_worker` once, and the chosen worker starts one timer that asks the
  backend to adopt orphan tasks every 30 seconds.

## Verification

- `spec/deferred/backends/disk_spec.rb`: a new `describe "#adopt_orphan_tasks"`. Write orphan
  WALs by hand, as the startup examples do. Lock a WAL from a second open file description to
  play another process (TC-03). Stub `Fiber.pause`, or run the call in a fiber, and stub
  `Iodine.stopping?`. For TC-04, make `@storage.flush` or `fsync` raise. For TC-07, stub
  `Process.clock_gettime`.
- `spec/deferred/deferred_spec.rb`: `__start_adoption` with Disk and Nil backends (stub
  `Rage::Internal.pick_a_worker` and `Iodine.run_every`); `__scan_orphan_tasks` calls
  `Queue#schedule` per yielded task (TC-02, TC-09, TC-10).
- `spec/deferred/dead_tasks_spec.rb`: the example that checks the retry warning gets the new
  text (TC-13).
- Commands:

  ```bash
  bundle exec rspec spec/deferred/backends/disk_spec.rb spec/deferred/deferred_spec.rb spec/deferred/dead_tasks_spec.rb
  bundle exec rubocop lib/rage/deferred spec/deferred
  bundle exec yardoc --fail-on-warning   # final stage
  ```

**Notes**

- Core tests: approved 2026-12-10 for TC-01, TC-02, TC-03, TC-04, TC-05, TC-15.

## Result

- Implementation PR:
