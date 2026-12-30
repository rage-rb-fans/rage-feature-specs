---
status: accepted
---

# ADR-003: A separate config key turns adoption on or off

## Context

Adoption is on by default in development and off in every other environment. An app must be able
to change this for each environment, so Rage needs a new public setting. A public setting is hard
to remove later, so its place and its name matter.

Rage loads an app's config in two steps. It first loads the file of the current environment
(`config/environments/production.rb`), then the initializers, which are shared by all
environments. When both set the same key, the initializer wins.

The disk backend already has its own options, which the app passes in one call:
`config.deferred.backend = :disk, path: "my_storage"`. Each call replaces all options of the
call before it.

## Options considered

### Option A: An option of the disk backend

```ruby
config.deferred.backend = :disk, adopt_orphaned_tasks: true
```

- The option sits where it applies: only the disk backend has files to adopt.
- It cannot be combined with `config.deferred.backend = nil`, where it would do nothing.
- The value differs between environments, but the other options usually do not, and one call
  sets them all. If an app sets `path` in one file and adoption in another, the later call
  removes the value of the earlier one. When `path` is the value that is lost, the server uses
  the default directory and no longer reads the pending tasks in the old one.
- The retry warning knows only the backend object, so every backend would need a new method that
  says whether adoption is on.

### Option B: A separate key

```ruby
config.deferred.adopt_orphaned_tasks = true
```

- An app changes adoption in one line, and the backend options stay as they are.
- The retry warning reads the value from the config. The backend contract does not change.
- With `config.deferred.backend = nil`, the key does nothing.
- A later backend that needs no adoption would also ignore the key.

## Decision

Use Option B. The setting exists to differ between environments, and Option A makes exactly this
use risky: a change to adoption can move the storage directory with no message.

The name is `adopt_orphaned_tasks`. It says which tasks the key is about. It does not say that a
worker does the work by itself on a timer, so the API docs of the key say it. We also considered
these names:

- `periodic_recovery` does not say what is recovered.
- `worker_polls_orphaned_tasks` says who does the work, but it is a long name written as a
  sentence, unlike the other Rage keys.
- `pick_up_external_tasks` can be read as tasks from another system.

## Consequences

- Rage has one more public config key. Changing its name later needs a deprecation.
- The key belongs to `Rage::Deferred`, not to one backend, so each later backend must decide what
  the key means for it.
