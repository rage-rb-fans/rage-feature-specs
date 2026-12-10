---
status: accepted
---

# ADR-002: One worker scans for orphan WALs

## Context

ADR-001 chose a periodic scan in running workers. It left one question open: which workers
scan.

A server is the set of processes that one `rage s` command starts. It has one or more worker
processes. `config.server.workers_count` sets their number: by default, 1 in development and
one per CPU core in other environments. Each worker is a separate process with its own reactor,
timers, and fibers.

- With two or more workers, Iodine forks them from a master process. Rage starts per-worker
  work, such as `pick_a_worker`, in Iodine's `on_start` callback. Iodine runs this callback only
  in workers, so the master never scans.
- With one worker, Iodine does not fork. The server process itself is the worker.

In this ADR, "each worker" and "every worker" mean every worker process of one server, and N is
their number. A console, a Rake task, or a script is not a worker, because it runs no server.
N does not count the workers of another server that uses the same storage directory.

Each worker holds its main WAL with an exclusive `flock`. A worker takes an orphan WAL with
`flock(LOCK_EX | LOCK_NB)`. This call never waits:
it fails at once when another process holds the lock. So when two workers race for the same
orphan WAL, only one of them gets it:

1. Workers W1 and W2 list the storage directory at the same time. Both see the orphan WAL X.
2. W1 calls `flock(LOCK_EX | LOCK_NB)` on X and gets the lock.
3. W2 makes the same call on X. The call fails, because W1 holds the lock.
4. W2 closes X and skips it. W1 adopts X.

So the lock alone stops two workers from adopting the same file. Both options below are safe
for this reason. They differ in cost and in where the adopted tasks run.

Rage already has a way to pick one worker for periodic work: `Rage::Internal.pick_a_worker`.
`config.deferred.schedule` uses it. It works like this:

- When a worker starts, it opens a lock file in the temp directory and tries a non-blocking
  lock on it.
- The worker that gets the lock runs the block. The other workers skip the block, and they do
  not try the lock again later.
- The name of the lock file ends with a random suffix. Rage picks the suffix once, in the
  server process, before Iodine forks any workers. So all workers of one server share one
  lock file, and another server uses another file.

## Options considered

Both options run the same scan: list the storage directory, try `flock(LOCK_EX | LOCK_NB)` on
each WAL that the worker does not hold, and adopt each file it locks. The options differ in
one thing: how many workers of a server run this scan on a timer.

- Option A: every worker runs its own scan timer.
- Option B: one worker runs the scan timer. The other workers never scan.

In both options, boot recovery stays as it is. Every worker that starts takes the orphan WALs
it finds at that moment, also a worker that never scans.

For example, a server has four workers, W1 to W4. Each worker holds its main WAL, so the storage
directory holds four WALs. Then a console exits and leaves the orphan WAL X. In Option B, W1 is
the chosen worker.

| | Option A: every worker scans | Option B: only W1 scans |
|---|---|---|
| Scan timers | 4, one in each worker | 1, in W1 |
| Work in every interval, also when no orphan WAL exists | 4 directory listings and 12 failed `flock` calls: each worker tries the main WALs of the other three | 1 directory listing and 3 failed `flock` calls: W1 tries the main WALs of W2, W3, and W4 |
| Who adopts X | The first worker that scans after X appears copies X into its own main WAL and runs the tasks | Always W1: it copies X into its own main WAL and runs the tasks |
| W1 is stuck in a long CPU loop | W2, W3, or W4 adopts X | No worker adopts X until W1 is free |

### Option A: Every worker scans and races on the lock

Each worker runs the scan on its own timer. No worker is special, so if one worker is busy for
a long time, the others still adopt. The adopted tasks also spread over the workers.

The cost grows with the number of workers. On every scan, each worker lists the directory and
tries the lock on every other worker's WAL. These lock tries always fail, because each worker
holds its own main WAL. With N workers, a scan costs N times more than with one scanner. The
server pays this also when no orphan WAL ever exists.

When an orphan WAL does appear, the workers try to lock it at the same time. Only one wins (the
steps in Context), but every scan still does N times the work.

### Option B: One worker scans, chosen by `Rage::Internal.pick_a_worker`

The whole server does one directory listing and about N non-blocking `flock` calls per scan.
The option reuses the part that `config.deferred.schedule` already uses, so it adds no new lock
and no new file.

With two or more workers, if the chosen worker dies, its role and its tasks move to the worker
that replaces it:

1. A server has the workers W1 to W4, and W1 is the scanner. W1 crashes.
2. The operating system frees every lock that W1 held: the lock on the lock file, and the lock
   on W1's main WAL. W1's main WAL is now an orphan WAL.
3. Iodine starts a new worker, W5. W5's boot recovery takes W1's WAL, as it takes any orphan
   WAL.
4. W5 tries the lock file, gets it, and becomes the scanner.

Why does W5 get the role in step 4, and not W2, W3, or W4, which were already running? Each
worker tries the lock file only once, when it starts. W2, W3, and W4 tried at their own start,
and they failed because W1 held the lock. So only a new worker can take the lock after W1
frees it.

With one worker, no worker replaces it. The worker is the server process itself, so a crash
stops the whole server, and no process adopts until the server starts again. The tasks are not
lost: after the crash, W1's main WAL is an orphan WAL, and boot recovery takes it at the next
start. Option A has the same gap, because with one worker both options have one scanner.

The option has two costs:

- All adopted tasks go to one worker. The chosen worker copies every orphan WAL that a scan
  finds into its own main WAL and runs the tasks. The main WALs of the other workers get no
  adopted tasks while these workers run. Orphan WALs are rare: one appears when a console or a
  script exits. So this extra load is small.
- While the chosen worker is busy, no other worker adopts. A worker is busy when a long CPU
  loop or a blocking call holds its only thread, so its timers wait. Scheduled tasks have the
  same delay today, because the timers of `config.deferred.schedule` also run in one worker
  that `pick_a_worker` chose.

## Decision

Use Option B. Orphan WALs are rare, so almost every scan finds nothing, and a scan that finds
nothing is pure cost. With one scanner, this cost stays the same for any number of workers.
The option also adds no new part.

Why not let every worker scan (Option A), so that adoption never waits for one busy worker and
the adopted tasks spread over all workers? Both gains matter only while an orphan WAL exists,
and that is rare. Option A pays N times the cost on every scan to get them.

## Consequences

- One worker per server lists the storage directory once per scan interval.
- Tasks from out-of-server processes run in the chosen worker.
- Two servers that share one storage directory (for example, during a rolling deploy) have one
  scanner each, because each server has its own lock file (see Context). The `flock` on each
  WAL still decides which scanner adopts it.
