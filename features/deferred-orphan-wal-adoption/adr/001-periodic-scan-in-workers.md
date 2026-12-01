---
status: proposed
---

# ADR-001: Discover orphan WALs by a periodic scan in running workers

## Context

A process without a running server (a console, a Rake task, a script) writes pending tasks to
its own WAL. A running worker must find that file and run its tasks without a restart.

Rage runs as one process with no external service and no separate workers. Every wait and
every file operation in a worker must not block the reactor for long. The out-of-server
process has no reactor, so it cannot run timers or fibers.

## Options considered

### Option A: Periodic scan in running workers

A worker lists the storage directory on an Iodine timer. It tries a non-blocking `flock` on
each WAL it does not own, and adopts the files it can lock.

- Works with any file system and needs no dependency.
- The writer needs no channel to the server.
- Costs one directory listing per interval when nothing is found.
- A task waits up to one interval after its WAL is released.

### Option B: File-system event watchers (inotify, kqueue)

- Needs a gem or native code, which is a new dependency in every app.
- Works differently on Linux and macOS.
- Is unreliable on Docker bind mounts and network file systems.
- An event says only that a file changed. The worker still has to check the lock, so Option
  A's logic is needed anyway.

### Option C: The writer notifies the server

Iodine pub/sub works only inside the server's own processes, and a console is outside them.
A Unix socket or port is a new listener with its own failure modes. If the server is down,
the notification is lost, and a scan or boot recovery is still needed.

### Option D: A separate adopter process

Breaks Rage's promise of one process with no separate workers.

### Option E: The out-of-server process runs its own tasks

The process has no reactor. User task code would run inside IRB or a Rake task, with that
process's lifetime and environment. The task still needs the WAL for at-least-once, so the
storage problem stays.

### Option F: Keep restart-only recovery

The current behavior. Out-of-process retry stays useless until a deploy or restart.

## Decision

Use Option A. It is the only option with no dependency, no new channel, and no new process,
and every other option still needs a lock check on the file.

Which worker scans (one chosen by a lock, or every worker racing on `LOCK_NB`) and the scan
interval are left to task 02's design.

## Consequences

- Each worker that scans lists the storage directory once per interval, also when no other
  process ever writes tasks.
- A task from an out-of-server process starts at most one interval after its WAL is free.
- The writer's release point decides how soon its WAL is free. Feature Q-01 decides it.
- Adoption becomes a runtime path. Unfinished tails, source deletion, and the worker's task
  counts matter while requests run, not only at boot.
