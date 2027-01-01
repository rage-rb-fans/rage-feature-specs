---
status: ready-for-development
---

# Remove unfinished records before a merge

## Goal

A process that takes over a WAL removes an unfinished record at its end before the first
append. Boot recovery copies only complete records. Today the next record written after an
unfinished one joins it into one line. That line fails its CRC, and replay drops both records.

## Context

On the default branch:

- `TasksStorage#initialize` (`lib/rage/deferred/backends/disk.rb:111-128`) opens every WAL in
  the storage directory. It locks each one it can with `LOCK_EX | LOCK_NB`. It keeps the first
  locked WAL as its main WAL and keeps the others for boot recovery. It never looks at the end
  of a file.
- Records are appended with `O_APPEND`. If the main WAL ends with an unfinished record, the
  first new record joins it.
- Boot recovery (`pending_tasks` → `recover_tasks`, `disk.rb:214-220` and `disk.rb:362-371`)
  copies each other WAL into the main WAL byte for byte, in 256 KiB chunks. An unfinished
  record at the end of one copied WAL joins the first record of the next copied WAL, or the
  first task the worker adds.
- Unfinished records come from a writer killed during a write, and from a worker that crashes
  in the middle of a copy (boot recovery or rotation).
- The dead-task store already solves this for its own file. `DeadTasksStorage#repair_torn_tail`
  (`disk.rb:716`) cuts the file back to `complete_record_end` (`disk.rb:660`) before each
  append.

Task 02 copies orphan WALs while the worker runs and needs WALs that end with a complete record.

## Requirements

A WAL record is one line: `<crc>:add:<task_id>:<publish_at>:<task>\n` or
`<crc>:rem:<task_id>\n`. The task payload is escaped with `String#dump`, so a record has no
newline before its end.

- When a process creates the disk backend, it cuts every WAL it locks back to the byte after
  its last newline. This happens right after the lock, before the process reads or writes the
  file. It covers the WAL kept as main WAL and the WALs that boot recovery copies later. The
  process is a worker at boot, or an out-of-server process on its first enqueue or
  `Rage::Deferred.dead_tasks` call.

  ```
  before the take-over                         after the take-over
  1a2b3c4d:add:1733650000-123-1:0:"..."\n      1a2b3c4d:add:1733650000-123-1:0:"..."\n
  5e6f7a8b:rem:1733650000-123-1\n              5e6f7a8b:rem:1733650000-123-1\n
  9c0d1e2f:add:1733650001-123-2:0:"\x04\b[     (removed)
  ```

- A record is complete when it ends with a newline. Its CRC does not matter. A complete record
  with a bad CRC stays, and replay skips it as today.
- A WAL with no newline becomes empty.
- A WAL that is empty or ends with a newline is not written to.
- Boot recovery copies the WALs after the cut, so it copies only complete records. Every
  record copied or added after them stays recoverable.
- **Runs twice:** a second take-over of the same WAL finds a newline at the end and changes
  nothing.
- **Stops halfway:** a crash after the cut and before the first append leaves a WAL with only
  complete records. A crash during an append leaves a new unfinished record, and the next
  take-over cuts it.
- **Fails:** if the tail read or the cut raises (`SystemCallError`), creating the backend
  raises that error. Today an open or a read of a WAL that fails in `initialize` raises in
  the same way.

The task does not:

- adopt WALs while the worker runs (task 02), or change how a creator locks a new WAL (task 03);
- repair a joined record in the middle of a WAL: it is a complete record with a bad CRC, and
  replay skips it;
- change which WALs a process takes over;
- change the dead-task store's behavior, the storage format, or the backend contract.

## Design

**Shared tail scan.** Move `complete_record_end`, `repair_torn_tail`, and
`TAIL_SCAN_CHUNK_SIZE` from `DeadTasksStorage` into a new module. The module is nested in the
`Disk` class body, right before `class TasksStorage`, like the two storage classes:

```ruby
# @private
module TornTail
  TAIL_SCAN_CHUNK_SIZE = 8_192

  private

  def complete_record_end(storage) # body moved unchanged
  def repair_torn_tail(storage)    # body moved unchanged
end
```

The bodies do not change. The two `@param storage` texts now say "an open WAL or dead-task
file", because both storages pass their files. The `repair_torn_tail` text adds "opened for
reading and writing", because `File#truncate` needs a writable file. `DeadTasksStorage` and `TasksStorage` both
`include` the module. The `DeadTasksStorage` call sites in
`add` and `with_snapshot` stay as they are. `DeadTasksStorage::TAIL_SCAN_CHUNK_SIZE` still
resolves through the include.

**Cut at take-over.** In `TasksStorage#initialize`, the take-over loop calls
`repair_torn_tail(file)` once after each successful `flock`:

```ruby
file = file_path.open("a+b")
if file.flock(File::LOCK_EX | File::LOCK_NB)
  repair_torn_tail(file)
  sleep 0.01 # reduce contention between workers
  file
else
  file.close
end
```

Happy path:

1. `initialize` globs the WALs, opens each one, and tries `flock(LOCK_EX | LOCK_NB)`, as
   today.
2. For each locked WAL, `repair_torn_tail` calls `complete_record_end`. It seeks to the end
   and reads the last byte. If the file is empty or the byte is `"\n"`, it returns without a
   write. Otherwise it reads back in 8 KiB chunks to the last `"\n"`, and `File#truncate` cuts
   the file at the byte after it, or at 0 when there is none.
3. The rest of `initialize` runs as today. The max-timestamp scan reads only complete records.
   `@storage_size = @storage.size` counts only the kept bytes.
4. `pending_tasks` → `recover_tasks` copies each recovered WAL from start to end, as today.
   Each copied WAL now ends with a newline, so the next copy or append starts a new line.

**Interfaces the tests call:** `Rage::Deferred::Backends::Disk.new(path:, prefix:,
fsync_frequency:)`, `#add_task`, `#pending_tasks`. All unchanged.

**Contract calls:** none added or changed. The backend contract and `Backends::Nil` do not
change.

**Reuses:** `DeadTasksStorage#complete_record_end` and `#repair_torn_tail`
(`disk.rb:660`, `disk.rb:716`), moved into `TornTail`; `recover_tasks`, unchanged.

**Blocking I/O:**

- `complete_record_end`: one `seek` and one 1-byte `read` per WAL a process takes over. A WAL
  with an unfinished record costs more 8 KiB reads, up to the size of that record. Runs once
  per WAL, only when the backend is created: at worker boot, or on the first use in an
  out-of-server process. Accepted: `initialize` already reads every taken-over WAL in full
  right after, in the max-timestamp scan.
- `File#truncate` (`ftruncate`): only for a WAL that ends with an unfinished record, so only
  after a crash or a kill. Accepted for the same reason.
- No `fsync`, `Thread`, or blocking `flock` is added. The request path does not change.

## Implementation constraints

- Cut right after the lock, before any read or write of the file, so the timestamp scan, the
  size count, replay, the copy, and the next append see only complete records.
- Never cut a WAL this process has not locked (Ownership constraint of the feature spec).
- Cut at the last newline only. Do not check CRCs, and do not cut back to the last valid
  record. A complete record with a bad CRC stays, as the feature spec requires.
- No `fsync` after the cut. The next `fsync` of the WAL (the timer, or `flush_tasks`) makes it
  durable with the records after it. If a power loss drops the cut before that, the next
  take-over cuts the same bytes again.
- Rejected: copy each recovered WAL only up to its last newline in `recover_tasks`, and leave
  the source unchanged. The main WAL still needs the cut at lock, so this is a second change
  for the same rule. A cut source loses nothing: the cut bytes are not a record.
- Rejected: a copy of the tail scan in `TasksStorage`. Two copies of a chunked backward scan
  can drift apart, and each needs its own chunk-boundary tests. The dead-task specs already
  test the shared one.
- Rejected: rescue an error from the cut and skip the WAL. The open and the timestamp scan
  in `initialize` raise on I/O errors today. A rescue for the cut alone is a new failure path
  that no requirement asks for.

## Acceptance criteria

- [ ] TC-01 (core, AC-13, AC-03) When a process takes over a WAL that ends with an unfinished
  record and then adds a task, the unfinished record is gone, and replay finds every task from
  the WAL's complete records and the new task.
- [ ] TC-02 (core, AC-14, AC-03) When boot recovery copies a WAL that ends with an unfinished
  record, the main WAL gets only that WAL's complete records, and replay finds every task from
  the main WAL and from each copied WAL, also the first task of the WAL copied after it.
- [ ] TC-03 (edge) If another process holds a WAL that ends with an unfinished record, creating
  the backend does not change that WAL.

## Verification

- Add examples to `spec/deferred/backends/disk_spec.rb`, under `describe "On Startup"`. Write
  the WAL fixtures by hand, as the existing startup examples do.
  - TC-01: one WAL with complete records and an unfinished record.
  - TC-02: three WALs, named so that `glob` order picks the main WAL first. The middle one
    ends with an unfinished record. One `#pending_tasks` call copies and replays. Do not call
    it twice: a second call copies the recovered WALs again, because `@recovered_storages` is
    never cleared.
  - TC-03: one WAL with a complete record and an unfinished record, locked by a second open
    file description of the test, which conflicts like another process.
- The `#add_dead_task` torn-tail examples stay unchanged and must pass. They cover the moved
  scan.
- Commands:

  ```bash
  bundle exec rspec spec/deferred/backends/disk_spec.rb
  bundle exec rubocop lib/rage/deferred/backends/disk.rb spec/deferred/backends/disk_spec.rb
  bundle exec yardoc --fail-on-warning   # final stage
  ```

**Notes**

- Core tests: approved 2026-12-08 for TC-01, TC-02.
- Edge tests: done 2026-12-08.
- Reviewed: 2026-12-09.

## Result

- Implementation PR: https://github.com/rage-rb/rage/pull/423
