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

One worker per server scans every 30 seconds, so a task from an out-of-server process waits at
most about 30 seconds after the process exits. Almost every scan finds nothing, so a scan must
cost almost nothing. To keep it cheap, the listing and the lock checks run in the timer
callback, on the root fiber, and a scheduled fiber starts only when the scan has locked an
orphan WAL or a failed source is due. A scan that finds nothing therefore starts no fiber and
no telemetry span.

A scan lists the WALs in the storage directory with the current prefix and storage version and
skips the adopter's main WAL and its failed sources. It opens every other WAL and tries
`flock(LOCK_EX | LOCK_NB)`. A failed lock means that the WAL has an owner, so the scan closes
the file without reading it.

Edge cases:

- A WAL that disappears between the listing and the open is skipped without a log line.
- A scan that finds a previous scan still running does nothing.
- With the Nil backend, no timer starts.
- After `Iodine.stopping?` becomes true, the timer starts no scan, and a running scan starts no
  new adoption.

**Adoption of one WAL.** The adopter holds the lock for the whole adoption, so no other process
takes the source in the meantime.

1. It cuts the source back to its last complete record (task 01).
2. It reads the source and keeps the newest entry for each task ID, as replay does: a `rem`
   record removes the task. It skips the records with a bad CRC and logs their count as a
   warning.
3. It loads each kept task. A task that fails with `ArgumentError`, `NameError`, or `TypeError`
   is logged with its ID and skipped: it is not copied, and the other tasks go on.
4. It appends the `add` record of each loaded task to its main WAL, unchanged: same task ID,
   same `publish_at`, same payload.
5. It makes the main WAL durable.
6. It deletes the source.
7. It adds the tasks to its immediate count and its delayed tasks.
8. It passes the tasks to the caller's block, and `Rage::Deferred` schedules each one with
   `Queue#schedule`, like a task replayed at boot. A delayed task runs at its `publish_at`, or
   at once if that time has passed.

Example: the source holds `add A`, `add B (publish_at 1765000000)`, `rem A`, and `add C` with
a payload whose class no longer exists. The adopter logs C, appends `add B` to its main WAL,
deletes the source, and calls the block with `[["B-id", context, 1765000000]]`.

While an adoption runs, a task removal does not start a rotation; a later removal starts it.
"No rotation during an adoption" in Implementation constraints gives the reason.

**Failures.**

**Raises before step 7** (a read, a write, the `fsync`, or the delete fails). Other fibers keep
writing to the main WAL during an adoption, so when a failure comes in the middle of the copy,
their records can already sit between its batches. For example, the adopter appends the first batch of the source's records to its main WAL and
pauses. During the pause, a request fiber enqueues a task, so the task's `add` record goes
after the batch. Then the adopter appends the next batch, and the write raises because the disk
is full.

After such a raise, the adopter:

- logs the error;
- keeps the source open and locked;
- passes no tasks from the source to the block, and does not change its counts.

The records that the adopter already copied stay in its main WAL. Because they share task IDs
with the source, replay runs each task once.

**Retry pause.** A failure such as a full disk can repeat on every attempt, so the adopter does
not retry at every scan. Instead, the same worker tries a failed source again at the first scan
after its pause. The pause is 60 seconds after the first failure and doubles after each later
failure, up to 5 minutes: 60 s, 120 s, 240 s, then 300 s. A success forgets the failures.
During the pause, the worker keeps the source locked, so other adopters skip it.

**Opens or locks with an error** (other than a missing file or a held lock). Here the adopter
has no file to hold, so it logs the error and gives the path the same retry pause, without a
lock. After the pause, the path is a new candidate again: if the file is then missing or
another process holds its lock, the scan skips and forgets it, like any other candidate.

**Stops halfway** (crash or shutdown). The adopter deletes the source only after the copy is
durable, so a crash never leaves a task in neither file. A crash or shutdown between the
durable copy and the delete leaves the tasks in both files. The next boot recovers each file, so
the tasks can run twice. A crash after the delete leaves the tasks in the main WAL.

**Runs twice** on the same WAL: the second attempt copies the records again, but the extra
copies do no harm, because replay keeps one entry per task ID. The counts change only once, on
the attempt that succeeds.

**Scheduling raises** for one task: `Rage::Deferred` logs it and removes the task, as boot
replay does.

**Retry warning.** After `DeadTask#retry` outside a running server, the warning is:
`Dead task <id> was retried; a running server can pick up the task after this process exits.`

**Boot replay.** `pending_tasks` uses the same task loader as the adoption, so it now also logs
and skips a task that fails with `TypeError` instead of stopping the replay ("One loader for
boot replay and adoption" in Implementation constraints).

The task does not:

- change how a creator locks a new WAL (task 03);
- release a WAL earlier in an out-of-server process;
- change `cleanup_storage` in rotation and boot recovery;
- add a config key, a telemetry span, a public method, or a storage format change;
- change the dead-task store.

**Rejected alternatives**

Why not truncate the main WAL back to where the adoption started? Other fibers append to the
main WAL between batches, so the cut would also remove their records: in the example under
"Raises before step 7", it would remove the request fiber's record, and that task would be
lost. So the adopter never truncates its main WAL.

Why not a retry pause of one scan interval (30 seconds) instead of two (60 seconds)? With one
interval, the retry can still come at the next scan. For example, a scan at time T adopts X, and
the attempt fails at T + 0.1 s, so X waits until T + 30.1 s. The timer fires the next scan a
little late, at T + 30.2 s, so the pause has passed, and this scan tries X again. The failed
source then repeats on every scan, which the feature spec forbids. With 60 seconds, the next
scan skips the source, even when the timer fires late.

## Design

**Backend method.** `start` replaces `pending_tasks` in the backend contract. `Rage::Deferred`
calls it once when a worker starts and gets every stored task through the block. It does not know
whether a task comes from boot recovery or from an adoption.

```ruby
# Rage::Deferred::Backends::Disk
# Yield the tasks left in the storage, then keep looking for the tasks that processes without
# a running server leave behind. Those tasks are yielded later, from a scheduled fiber.
# @yieldparam tasks [Array<(String, Array, Integer, nil)>] task ID, context, publish_at
# @return [void]
def start(&block)
  # boot recovery comes before the first scan
  block.call(pending_tasks)
  @orphan_scanner.start(&block)
end
```

In the contract comment above the class, the `pending_tasks` line becomes: `start` — called once
when a worker starts; yields the tasks this worker has to run, as a list of
`[task_id, context, publish_at]`, in one or more batches, at once or later. `Disk#pending_tasks`
stays as it is, but outside the contract. In `Backends::Nil`, an empty `start` replaces
`pending_tasks`.

The adoption has two parts in two classes (`lib/rage/deferred/backends/disk.rb`). A new class,
`OrphanScanner`, finds orphan WALs, holds the failed sources, and runs the fiber.
`TasksStorage#merge` copies one WAL into the main WAL, because the copy changes the state of
`TasksStorage`: its main WAL, its size, and its task counts. `Disk#initialize` creates both
objects and passes the storage to the scanner (`OrphanScanner.new(@tasks_storage, path:,
prefix:)`). The scanner uses `TasksStorage`, and `TasksStorage` does not know the scanner.

**`OrphanScanner`** (new, `# @private`):

- Constants: `SCAN_INTERVAL = 30_000` (ms), `RETRY_PAUSE = 60`, `MAX_RETRY_PAUSE = 300`
  (seconds).
- `initialize(tasks_storage, path:, prefix:)`: the WAL prefix with
  `TasksStorage::STORAGE_VERSION`, `@running = false` (a scan that starts while an adoption runs
  does nothing), `@failed_sources = {}` (path → `{ file:, failures:, retry_at: }`; `file` is `nil`
  when the open or lock raised).
- `start(&block)`:

  ```ruby
  def start(&block)
    Rage::Internal.pick_a_worker(purpose: "deferred-adoption") do
      Iodine.run_every(SCAN_INTERVAL) do
        next if Iodine.stopping? || @running

        files = take_files
        adopt_files(files, &block) unless files.empty?
      rescue => e
        puts "ERROR: Failed to scan for orphan deferred tasks: #{e.class} (#{e.message})"
      end
    end
  end
  ```

  Each tick is one scan. It does nothing while an adoption runs. The `glob` runs on the root
  fiber, inside the timer callback, where an error that nothing rescues reaches only Iodine's
  log. So the timer block rescues the error and logs it.

`take_files` (private) returns the taken files, locked by this process. It runs with no yield on
the caller's fiber, which in the server is the timer callback on the root fiber.

1. Due failed sources (`retry_at <=` now, monotonic clock): an entry with a `file` is taken as
   it is. An entry without a `file` is deleted from `@failed_sources`, and its path joins the
   new candidates.
2. New candidates: each path from `@storage_path.glob("#{@storage_prefix}-*")` that is not
   `@tasks_storage.path` (the main WAL) and not in `@failed_sources`, plus the paths from step 1.
   `take_file(path, failures)` for each, where `failures` is 0 for a new path and the stored count
   for a path from step 1, so a repeated open error also doubles its pause:
   - `File.open(path, "r+b")`; `Errno::ENOENT` → skip.
   - `flock(LOCK_EX | LOCK_NB)` false → `close`, skip.
   - `file.stat.nlink.zero?` (its owner deleted it after the open) → `close`, skip.
   - another `SystemCallError` → log, record the path in `@failed_sources` with no `file`,
     `failures + 1`, and the next `retry_at`.

   A skip forgets the path. `@failed_sources` holds a `file` only while the adopter holds its
   lock.

`adopt_files(files, &block)` (private) sets `@running = true`, then `Fiber.schedule`s a fiber
with a `rescue` that logs and an `ensure` that sets `@running = false`. The fiber:

- for each taken file, stops if `Iodine.stopping?` and calls `@tasks_storage.merge(file)`. On
  success, it deletes the path from `@failed_sources` and keeps the tasks. On `StandardError`, it
  logs `ERROR: Failed to adopt deferred tasks from <path>: (<class>) <message>`, keeps the file in
  `@failed_sources`, increases `failures`, and sets
  `retry_at = now + [RETRY_PAUSE * 2**(failures - 1), MAX_RETRY_PAUSE].min`;
- calls the block once with the kept tasks, unless there are none.

Shutdown can stop the fiber before it reaches every taken file:

1. A scan takes two orphan WALs, X and Y, and starts the fiber.
2. The fiber adopts X.
3. Iodine starts stopping.
4. Before Y, the fiber checks `Iodine.stopping?` and stops. Y stays open and locked.
5. The worker exits, so the operating system frees the lock on Y. The next boot recovery takes
   Y.

**`TasksStorage` changes:**

- Constant: `ADOPTION_BATCH_SIZE = 100`.
- New state in `initialize`: `@merging = false`.
- `path` (public, `# @private`) returns the path of the main WAL, for the scan's skip.
- `remove` starts a rotation only when `!@merging` too. A rotation that the adoption held back
  starts at a later `remove` ("No rotation during an adoption" in Implementation constraints).
- `pending_tasks` is split into two private helpers, shared with the adoption:
  - `wal_entries(storage)` → `[Hash{task_id => entry}, corrupted_count]`, with the parse loop of
    `pending_tasks` as its body. If the caller gives a block, it yields the line number before it
    parses each line. Boot gives none: it runs on the root fiber, where `Fiber.pause` raises.
  - `load_entry(task_id, entry)` → `[task_id, task, publish_at, serialized_task]`, or `nil`
    after it logs `ArgumentError`, `NameError`, or `TypeError`.
  - `pending_tasks` keeps its warning text and its counting.

`merge(file)` (public, `# @private`) sets `@merging = true` first and sets it back to `false` in
an `ensure`. The happy path:

1. `repair_torn_tail(file)` (task 01).
2. `entries, corrupted = wal_entries(file.tap(&:rewind))`, with a block that calls `Fiber.pause`
   every `ADOPTION_BATCH_SIZE` lines; log the corrupted count as `pending_tasks` does.
3. For each slice of `ADOPTION_BATCH_SIZE` entries: `load_entry` each one; keep the loaded
   ones. Then `Fiber.blocking { write_to_storage(lines.join); @storage.flush }` and
   `Fiber.pause`.
4. `Fiber.blocking { sync! }` — `fsync` of the main WAL and its directory.
5. `File.unlink(file.path)`, then `file.close`. The unlink comes first ("Unlink the source
   before closing it" in Implementation constraints).
6. For each loaded task: a delayed one goes into `@delayed_tasks[task_id] = [serialized_task,
   publish_at]`, an immediate one adds 1 to `@immediate_tasks_in_queue`.
7. Return `[task_id, task, publish_at]` for each loaded task.

Steps 5 to 7 run with no yield between them. A raise in steps 1 to 5 leaves the counts as they
were.

**`Rage::Deferred` changes** (`lib/rage/deferred/deferred.rb`):

```ruby
# @private
def self.__load_tasks
  __backend.start { |tasks| __schedule_stored_tasks(tasks) }
end
```

`__schedule_stored_tasks(tasks)` is the loop body of `__load_tasks`, moved unchanged: compute
`publish_in`, call `__queue.schedule`, and on a raise log and call `__backend.remove_task`.
`__initialize` does not change.

**Retry warning** (`lib/rage/deferred/dead_task.rb:105`): the new text from Requirements. The
YARD of `#retry` adds one sentence after "the new task does not run in this process": "A
running server can pick it up after this process exits." `CHANGELOG.md` gets one `[Deferred]`
entry under Unreleased.

**Interfaces the tests call:**

- `Rage::Deferred::Backends::Disk#start { |tasks| ... }` yields
  `Array<[String, Array, Integer|nil]>`: once at once, with the tasks left in the storage (the
  list can be empty), and once per scan that adopted tasks, from a fiber it schedules. Tests run
  a scan by calling the block that `start` gives to `Iodine.run_every(30_000)`. They stub
  `Fiber.schedule` to run its block at once, and stub `Fiber.pause`.
- `Rage::Deferred::Backends::Nil#start`: yields nothing.
- `Rage::Deferred.__load_tasks`.
- `Rage::Deferred::Backends::Disk.new(path:, prefix:, fsync_frequency:)`, `#add_task`,
  `#remove_task`, `#pending_tasks`: unchanged.
- `Rage::Deferred::DeadTask#retry`: unchanged signature.

**Contract calls:**

- `__load_tasks`: `__backend.start` once per worker start, with a block.
- The block: `__queue.schedule(task_id, context, publish_in:)` once per task;
  `__backend.remove_task(task_id)` once for a task whose `schedule` raised.
- `Disk#start`: the block once with the tasks left in the storage, then
  `Rage::Internal.pick_a_worker(purpose: "deferred-adoption")` once; in the chosen worker,
  `Iodine.run_every(30_000)` once. Nothing with the Nil backend.
- Each tick: `Iodine.stopping?` once; unless stopping and unless an adoption runs, `take_files`
  once, then `adopt_files` once with the block if it took a file.
- `adopt_files`: `Fiber.schedule` once; never called when no file was taken;
  `Iodine.stopping?` once before each taken file. A failed attempt calls nothing for that file
  after its raise.

**Reuses:** `Rage::Internal.pick_a_worker`; `TornTail#repair_torn_tail` (task 01);
`TasksStorage#write_to_storage` and `#sync!`; the parse and load code of `pending_tasks`, moved
into `wal_entries` and `load_entry`; the loop body of `__load_tasks`, moved into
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

**Rejected alternatives**

Why not keep the timer in `Rage::Deferred` and let it ask the backend to scan? The 30-second
interval and the one-worker rule come from the cost of `glob` and `flock`, so they are facts about
the disk backend. A Redis or SQL backend would need other values, or no timer at all.
`Rage::Deferred` still decides when a task runs, because it schedules each yielded task with
`Queue#schedule`. The backend decides only when to look at its own files.

Why not keep `pending_tasks` in the contract and add a second method for the tasks found later?
`Rage::Deferred` would then know that stored tasks have two sources, and it would have to call the
two methods in the right order, because boot recovery must come before the first scan. With one
method, the order stays inside the disk backend.

Why not let the backend call `Queue#schedule` itself? The storage layer would then depend on the
queue layer, and every backend would repeat the scheduling and its error handling.

Why not let `remove` read the scanner's `@running` instead of a flag of its own? Then
`TasksStorage` would know the scanner, and the scanner knows `TasksStorage`: a circular
dependency. With its own flag, the rotation guard sits in the class whose data it protects, and
it covers every call to `merge`. The scanner keeps `@running` only to stop a second scan. The two
flags differ in one way: `@merging` turns back to `false` between two files and during the
scheduling at the end. Neither needs the guard: the loop does not pause between two files, and
the scheduling copies nothing.

## Implementation constraints

Follows ADR-001 and ADR-002.

**Lock before any access.** Never read, write, or delete a WAL without the adopter's own
`LOCK_EX | LOCK_NB` lock on it; otherwise the owner and the adopter write to one file with no
coordination, and records are lost (the feature spec's Ownership constraint). The adopter
already holds its main WAL and its failed sources, so the scan skips them by path. Old WALs
that wait for `cleanup_storage` fail the lock, so the scan skips them too.

**Open a candidate with `"r+b"`, not `"a+b"`.** The owner of a candidate can delete it between
the listing and the open. In that case, an open with `"a+b"` creates the missing file, so an
empty WAL appears again. An open with `"r+b"` fails with `Errno::ENOENT` instead, and the scan
skips the WAL.

**Skip a WAL that was deleted before the lock.** Two servers can share one storage directory, for
example during a deploy, and each has its own adopter. The other adopter can delete a WAL and
free its lock just after this scan opens it, so the scan locks a file that has no name. Without a
check, the adopter copies the tasks a second time, and its own delete then fails because the name
is gone. The WAL becomes a failed source that fails on every retry until the worker restarts, and
the next boot runs its tasks again. So the scan checks `nlink` after the lock. The check protects
only the adopter. A process that takes a deleted WAL as its main WAL can still lose its tasks, and
the feature spec accepts that risk (Non-goals).

**Write the copy and make it durable inside `Fiber.blocking`.** Without it, a full disk loses
the adopted tasks. On Ruby 3.x, a write in a scheduled fiber goes through `io_write`, which puts
the bytes into Iodine's write queue and reports success (Context). When the disk is full,
Iodine's write fails, but the error never reaches Ruby, so the copy looks durable to the
adopter: it deletes the source, and the tasks are in neither file. Inside `Fiber.blocking`,
`write`, `flush`, and `fsync` are direct system calls that raise on error.

**Flush in the same `Fiber.blocking` block as the batch write.** `@storage.flush` runs inside
the same block as `write_to_storage`; otherwise the batch can still go through the queue that
hides errors. Ruby keeps a small batch in its write buffer, so the batch can still be there
when the block ends. A later write from another fiber to the main WAL then sends the buffer,
with the batch in it, through `write_async`.

**`Fiber.pause` runs outside `Fiber.blocking`, between batches.**

**Delete the source before the counts change.** With the other order, one failed attempt counts
the tasks twice. The adopter adds the tasks to its counts, and then `File.unlink` raises, so the
source becomes a failed source. When a later attempt succeeds, it adds the same tasks to the
counts again. The immediate count then stays above zero after all tasks finish, so the WAL
never rotates. With the delete first, a raise in `unlink` leaves the counts as they were, so
the retry counts the tasks once.

**Unlink the source before closing it.** With close first, another process can lose its tasks:

1. The adopter closes the source. This frees the lock at once, but the file keeps its name
   until the unlink.
2. Between the two calls, the file looks like any orphan WAL. So another process opens and
   locks it, and takes it as its main WAL.
3. The adopter unlinks the file.
4. The other process writes its tasks to a file that has no name. No later boot can find those
   tasks.

With the unlink first, no new open finds the file, so no process can lock it while it still has
a name.

**No rotation during an adoption.** A rotation that starts during an adoption can delete the
copied records together with the old main WAL. This is why `remove` checks `@merging`:

1. The adopter appends the first batch of the source to its main WAL, then pauses. The batch
   takes the WAL over the size limit.
2. Another fiber removes a task. No immediate task is waiting, so `remove` starts a rotation.
3. The rotation replaces the main WAL with a new file and copies the delayed tasks it counts.
   The adopted tasks are not counted yet, because the adopter counts them only after the
   delete.
4. The adopter appends the rest to the new file, syncs it, and deletes the source.
5. One fsync interval later, the rotation deletes the old file, with the first batch in it.

The tasks of the first batch are then in no WAL.

**Size limit.** Adoption does not raise the size limit (`write_to_storage` without
`adjust_size_limit`), as the feature spec requires, so if the copy takes the WAL over the limit,
the WAL rotates as usual. The only exception is an adoption during a rotation, which is allowed
(Rejected alternatives below): the rotation writes its copy with `adjust_size_limit: true`, so
the adopted bytes can make it raise the size limit. The WAL then rotates later than usual, and
the next rotation sets the limit back to the default. This side effect is accepted.

**Copy only the `add` records of loaded tasks, not the whole file.** A task that fails to load
must not be copied, and the `rem` records of the source have no meaning in the main WAL.

**One loader for boot replay and adoption.** `pending_tasks` and the adoption load each task
with the same `load_entry`, because both read the same record format and two loaders would
drift apart. This rule changes boot replay in one way only ("Boot replay" in Requirements): a
`TypeError` that stops the replay becomes a log line. The dead-task store already rescues the
same three errors (`disk.rb:478`, `disk.rb:516`).

**Scan interval: 30 seconds.** Today a task from an out-of-server process waits for the next
restart, so a wait of up to 30 seconds is enough. A shorter interval would add cost that most
apps get nothing for, because the scan runs in every app with the Disk backend, even in apps
that never write tasks outside the server.

**Constants, not config keys.** The scan interval (30 s) and the retry pause (60 s to 5 min) are
constants. Both live in `OrphanScanner`: the interval because it comes from the cost of a scan on
disk, and the retry pause because it belongs to the failed sources that the scanner holds.

**Rejected alternatives**

Why not wait one fsync interval before the delete, as `rotate_storage` does? Nothing checks
that the timer `fsync` ran or that it succeeded.

Why not also stop a scan from adopting while a rotation runs? The other order is safe:

1. A task removal starts a rotation. The rotation takes the old WAL away and puts the new main
   WAL in place at once, with no yield between the two.
2. The rotation copies its delayed tasks in batches and pauses between them.
3. During a pause, a scan starts an adoption. The old WAL is already out of use, so every batch
   of the adoption goes to the new main WAL.
4. Later, the rotation deletes the old WAL. The old WAL holds no adopted record.

The feature spec requires task 03 to keep the switch from the old WAL to the new one (step 1)
free of yields. The one side effect is in "Size limit".

Why not a scan interval of 60 seconds? A scan costs one listing and a few failed `flock` calls,
so 60 seconds saves almost nothing, and the wait doubles.

Why not let every worker scan? With N workers, every scan would cost N times more, even when no
orphan WAL exists. [ADR-002](../adr/002-one-worker-scans.md) records this choice.

Why not start a fiber on every tick and scan inside it? A scan almost always finds nothing, and
every fiber that a timer starts is a `core.fiber.dispatch` span, so apps with a telemetry
handler would get about 2,900 empty spans per day per server. With this design, the span
appears only when a WAL is adopted. The span's docs already name deferred tasks, so they do not
change.

Why not start the timer when the backend is created? An out-of-server process creates the backend
too, and only a worker may scan. `Rage::Deferred` calls `start` only when a worker starts.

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

- [ ] TC-01 (core, AC-01, AC-05) When a scan finds an orphan WAL, the block given to `start` gets
  each live task with its task ID, context, and `publish_at`, the main WAL replays them, and the
  source WAL is gone. A task the source marked removed is not yielded.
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
  With the Nil backend, no timer starts.
- [ ] TC-10 (edge, AC-10) After `Iodine.stopping?` is true, the timer starts no scan, and a scan
  in progress adopts no further WAL.
- [ ] TC-11 (edge, AC-06) While a worker adopts a WAL with more records than one batch, other
  fibers run before the adoption ends.
- [ ] TC-12 (edge, AC-07) While an adoption runs, a task removal does not start a rotation.
- [ ] TC-13 (edge, AC-11) When `DeadTask#retry` runs outside a running server, the warning says
  that a running server can pick up the task after this process exits.
- [ ] TC-14 (edge) If a WAL disappears between the listing and the open, the adoption skips it
  without an error and creates no file.
- [ ] TC-15 (core, AC-01) When a worker starts, the disk backend's `start` yields the tasks left in
  the storage and calls `Rage::Internal.pick_a_worker` once. The chosen worker starts one timer
  that scans for orphan WALs every 30 seconds. The other workers start none.
- [ ] TC-16 (edge, AC-16) While an adoption runs, a scan takes no WAL and starts no fiber.
- [ ] TC-17 (edge) If a task fails to load with `TypeError` during boot replay, it is logged and
  skipped, and the other tasks are replayed.
- [ ] TC-19 (edge) If another process deletes a WAL after the scan opens it and before the scan
  locks it, the scan skips the WAL.

## Verification

- `spec/deferred/backends/disk_spec.rb`: a new `describe "#start"`. Write orphan WALs by hand,
  as the startup examples do. Stub `Rage::Internal.pick_a_worker` and
  `Iodine.run_every(30_000)`, and call the timer's block to run a scan (TC-10, TC-15). Lock a
  WAL from a second open file description to play another process (TC-03). Stub `Fiber.pause`,
  or run the call in a fiber, and stub `Iodine.stopping?`. For TC-04, make `fsync` raise. For
  TC-07, stub `Process.clock_gettime`. TC-11 runs in a real reactor (`within_reactor`). For
  TC-16, a second scan runs while `Fiber.pause` holds the first adoption. For TC-19, the WAL is
  deleted right after the open.
- `spec/deferred/backends/disk_spec.rb`, `describe "#pending_tasks"`: a task that fails to load
  with `TypeError` (TC-17). TC-06 checks the log line, which comes from the same `load_entry`.
- `spec/deferred/deferred_spec.rb`, `describe ".__load_tasks"`: calls `Queue#schedule` per task
  that the backend's `start` yields (TC-02); with the Nil backend, no timer starts (TC-09).
- `spec/deferred/queue_spec.rb`: a delay that has passed schedules the task at once (TC-02).
- `spec/deferred/dead_tasks_spec.rb`: the example that checks the retry warning gets the new
  text (TC-13).
- Commands:

  ```bash
  bundle exec rspec spec/deferred/backends/disk_spec.rb spec/deferred/deferred_spec.rb spec/deferred/dead_tasks_spec.rb spec/deferred/queue_spec.rb
  bundle exec rubocop lib/rage/deferred spec/deferred
  bundle exec yardoc --fail-on-warning   # final stage
  ```

**Notes**

- Core tests: approved 2026-12-15 for TC-01, TC-02, TC-03, TC-04, TC-05, TC-15.
- Edge tests: done 2026-12-14.
- Decided: no test for "Scheduling raises" (TC-18, dropped). The loop is moved unchanged from
  `__load_tasks`, and no real input was found that makes `Queue#schedule` raise.

## Result

- Implementation PR: https://github.com/rage-rb/rage/pull/423
