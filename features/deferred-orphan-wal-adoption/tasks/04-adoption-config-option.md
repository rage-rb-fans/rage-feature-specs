---
status: ready-for-development
---

# A config option turns adoption on or off

## Goal

Add the key `config.deferred.adopt_orphaned_tasks`. With it, an app decides for each environment
whether a running server adopts orphaned tasks. If the app does not set the key, adoption is on
in development and off in every other environment. The warning after an out-of-process retry
follows the key, so it never promises a pickup that is turned off.

## Context

On the default branch, no adoption exists, and a retry outside a running server always warns that
a server restart is required (`lib/rage/deferred/dead_task.rb:105`). Task 02 adds the scan, which
runs in every environment with the disk backend, and changes the warning to say that a running
server can pick up the task. This task makes both depend on the config.

`Rage::Deferred` is autoloaded: its file is read when some code first names the constant. That
file registers the start hook that runs boot recovery and, after task 02, starts the scan. If
nothing names the constant at boot, a server starts with no scan. This happens in three cases:

- In development, app classes are not loaded at boot. `CodeLoader#configure_components`
  (`lib/rage/code_loader.rb:77`) loads `Rage::Deferred` if the app set `backend` or
  `backpressure`, or if the default storage directory has a deferred file.
- In production, app classes are loaded at boot, and a class that includes
  `Rage::Deferred::Task` names the constant. An app that only calls `Rage::Deferred.wrap` inside
  its methods does not name it until the first call.
- In a Rails app, Rails loads the code, and `configure_components` never runs.

`config.deferred.backend=` (`lib/rage/configuration.rb:926`) covers all three cases already,
because the setter itself names `Rage::Deferred::Backends::Disk`.

Checked by running on Ruby 3.3.0:

- A production app with only a `wrap` call inside a method boots without `Rage::Deferred`. The
  same app boots with it when the config sets `backend`.
- When a setter names `Rage::Deferred` in the environment file, the server starts the 30-second
  scan timer, in development and in production, with an empty storage directory.

The Rails case was not run. It comes from reading `lib/rage/rails.rb`, which never calls
`CodeLoader#setup`.

## Requirements

**The key.** `config.deferred.adopt_orphaned_tasks` takes `true` or `false`:

```ruby
# config/environments/production.rb
Rage.configure do
  config.deferred.adopt_orphaned_tasks = true
end
```

| The app sets | Development | Every other environment |
| --- | --- | --- |
| nothing | on | off |
| `true` | on | on |
| `false` | off | off |

The reader with the same name returns the value that applies, also when the app did not set it.
The key and `config.deferred.backend=` do not affect each other, in whichever order the app sets
them. The app sets the key in an environment file or an initializer. A change after
`Rage::Deferred` has created its backend does not start or stop the scan.

**Adoption on.** The server scans as task 02 describes. When the app sets the key to `true`, the
scan starts with the server in every environment, also when the storage has no deferred file and
no app code has used `Rage::Deferred`.

**Adoption off.** No worker scans, and no timer or lock file exists for the scan. Boot recovery
does not change: a worker that starts still takes the orphan WALs and runs their tasks.

**With `config.deferred.backend = nil`**, the key does nothing and raises nothing, because this
backend stores no tasks.

**Retry warning.** After `DeadTask#retry` outside a running server, the warning is:

- adoption on: `Dead task <id> was retried; a running server can pick up the task after this
  process exits.`
- adoption off: `Dead task <id> was retried; server restart is required.`

The process that retries reads its own config. If a console runs in another environment than the
server, the warning describes the console's environment.

The task does not:

- make the scan interval or the retry pause configurable;
- start the scan in a development server that has not loaded `Rage::Deferred` when the app relies
  on the default (a non-goal of the feature);
- change boot recovery, or which WALs an out-of-server process takes over;
- add a line to the generated app templates.

## Design

**Config** (`Rage::Configuration::Deferred`, `lib/rage/configuration.rb`). `initialize` sets the
default, as `Server#initialize` does for `workers_count`. The setter loads `Rage::Deferred` when
the value is on:

```ruby
def initialize
  @configured = false
  @schedule_blocks = []
  @adopt_orphaned_tasks = Rage.env.development?
end

# @return [Boolean]
attr_reader :adopt_orphaned_tasks

def adopt_orphaned_tasks=(value)
  @adopt_orphaned_tasks = value

  # load the module, so that the scan starts with the server even if no app code has used it yet
  Rage::Deferred if value
end
```

`backend` passes the value to the backend it creates:

```ruby
@backend_class.new(**@backend_options, adopt_orphaned_tasks: @adopt_orphaned_tasks)
```

The value is added here and not in `parse_disk_backend_options`, because `backend=` can run
before the app sets the key.

The YARD text of the key carries what its name does not say:

> Specify whether a running server adopts orphaned tasks: tasks enqueued by a process that has
> exited, such as a console, a Rake task, or a script. When enabled, a server worker regularly
> looks for such tasks and runs them, with no restart. When disabled, they wait until a server
> worker starts, for example after a server restart. Defaults to `true` in development and `false`
> in all other environments. With the default, a development server may start looking only after
> the app first uses `Rage::Deferred`; set the key to `true` to start with the server. Set it in an
> environment file or an initializer. Has no effect when `backend` is `nil`.

**Disk backend** (`lib/rage/deferred/backends/disk.rb`). `Disk#initialize` takes a new required
keyword, `adopt_orphaned_tasks:`, and creates the `OrphanScanner` only when it is on. `Disk#start`
yields the tasks of boot recovery as before, then calls `@orphan_scanner&.start(&block)`.
`Backends::Nil#initialize` already accepts any keyword, so it does not change.

**Retry warning** (`lib/rage/deferred/dead_task.rb`). Outside a running server, `retry` calls a
new private method, `warn_task_not_running`, which picks one of the two texts by
`Rage.config.deferred.adopt_orphaned_tasks`. In the YARD of `retry`, the sentence "A
running server can pick it up after this process exits." becomes: "If
`config.deferred.adopt_orphaned_tasks` is enabled, a running server can pick it up after this
process exits. Otherwise, it waits until a server worker starts, for example after a server
restart."

**What happens at server start**, with the key set to `true` in `production.rb`:

1. Rage loads the environment file. The setter stores the value and loads `Rage::Deferred`, which
   registers its start hook.
2. The server starts, and the hook runs in each worker. `Rage::Deferred.__backend` calls
   `Rage.config.deferred.backend` once, which creates the disk backend with
   `adopt_orphaned_tasks: true`.
3. `Rage::Deferred.__load_tasks` calls the backend's `start` once. It yields the tasks of boot
   recovery, then starts the scan in one worker.

With the key off, step 3 ends after boot recovery: `Rage::Internal.pick_a_worker` is not called
with `purpose: "deferred-adoption"`, and `Iodine.run_every(30_000)` is not called.

**Interfaces the tests call:**

- `Rage::Configuration::Deferred#adopt_orphaned_tasks`, `#adopt_orphaned_tasks=`, and `#backend`.
- `Rage::Deferred::Backends::Disk.new(path:, prefix:, fsync_frequency:, adopt_orphaned_tasks:)`
  and `#start { |tasks| ... }`.
- `Rage::Deferred::DeadTask#retry`: unchanged signature.

**Reuses:** the autoload of `Rage::Deferred`, as `backend=` uses it; the default by environment,
as in `Server#initialize`; `OrphanScanner` (task 02).

**Public surface:** one new config key (Q-01). Nothing that exists on the default branch breaks.

**Blocking I/O:** none. With adoption off, the scan's file calls from task 02 are gone too.

## Implementation constraints

Follows ADR-003 (a separate key), ADR-001 and ADR-002 (the scan that the key controls).

**The setter loads `Rage::Deferred`.** The start hook exists only after the module is loaded, so
without this line an app can turn adoption on and get no scan and no error. The line belongs in
the setter, because the setter runs in all three cases in Context.

**The default does not load `Rage::Deferred`.** Only the setter does. Otherwise every development
server would create a storage file, also in apps that never use deferred tasks.

**The backend gets the value as an argument.** The disk backend does not read `Rage.config`, the
same as for `path` and `prefix`. The keyword is required, like the other three, so the default
lives only in the config.

**Rejected alternatives**

Why not mark the config as `configured?` and let `CodeLoader#configure_components` load the
module, as `backpressure=` does? That method acts only in development and never runs in a Rails
app, so a Rails app or a production app that only uses `wrap` would turn adoption on and get no
scan.

Why not start the scanner always and check the key on each tick? Every production server would
then keep a timer and a lock file for a feature that is off.

## Acceptance criteria

- [ ] TC-01 (core, AC-18) When the app does not set the key, adoption is on in development and off
  in every other environment.
- [ ] TC-02 (core, AC-19) When the app sets the key, the backend gets that value in every
  environment, whether the app sets `backend` before or after the key.
- [ ] TC-03 (core, AC-17) While adoption is off in the server's config, a worker process that
  starts (at server start, or as the replacement of a crashed worker) starts no scan timer, and
  its boot recovery still takes the orphan WALs and yields their tasks.
- [ ] TC-04 (edge, AC-20) When `DeadTask#retry` runs outside a running server with adoption off,
  the warning says that a server restart is required.
- [ ] TC-05 (edge, AC-11) When `DeadTask#retry` runs outside a running server with adoption on, the
  warning says that a running server can pick up the task after this process exits.
- [ ] TC-06 (edge, AC-19, AC-21) When the app sets the key to `true`, `Rage::Deferred` is loaded
  before the server starts, in development and in production, also when no app code uses it.
- [ ] TC-07 (edge) If the app sets the key to `true` and `backend` to `nil`, the backend is created
  without an error and starts no timer.
- [ ] TC-08 (edge) When the app sets the key to `false`, or does not set it, the key does not load
  `Rage::Deferred` at boot.

## Open questions

- Q-01: Is `config.deferred.adopt_orphaned_tasks` the right public key, with adoption off by
  default outside development? Users see one new key. The alternative is an option of
  `config.deferred.backend = :disk` (ADR-003). Decides: maintainer. Recommendation: the separate
  key, with this name and this default.

## Verification

- `spec/configuration_spec.rb`, `describe "#deferred"`: TC-01, TC-02, TC-07. Stub `Rage.env` with
  a double that answers `development?`. Do not build a `Rage::Env` for another environment: its
  constructor redefines `test?` and `development?` on the class, for the whole suite.
- `spec/deferred/backends/disk_spec.rb`, `describe "#start"`: TC-03. Every `Disk.new` in this file
  and in `spec/deferred/dead_tasks_integration_spec.rb` gets the new keyword; the scan examples of
  task 02 pass `true`.
- `spec/deferred/dead_tasks_spec.rb`: the example for the retry warning becomes two, one for each
  value (TC-04, TC-05).
- TC-06 and TC-08 need a new Ruby process, because the suite has already loaded `Rage::Deferred`.
- Commands:

  ```bash
  bundle exec rspec spec/configuration_spec.rb spec/deferred/backends/disk_spec.rb spec/deferred/dead_tasks_spec.rb spec/deferred/dead_tasks_integration_spec.rb
  bundle exec rubocop lib/rage/configuration.rb lib/rage/deferred spec/configuration_spec.rb spec/deferred
  bundle exec yardoc --fail-on-warning   # final stage
  ```

**Notes**

- Started from: 53dc27f (Adopt orphan pending-task WALs in a running worker).
- Core tests: approved 2026-12-30 for TC-01, TC-02, TC-03.
- Edge tests: done 2026-12-30.
- Reviewed: 2026-12-30.
- Decided: in a Rails app in development, the default starts the scan when the server first uses
  `Rage::Deferred`, not at boot. This is accepted, because the task is only delayed, and setting the
  key to `true` starts the scan with the server.
- Decided: the approved core tests of task 02 may pass `adopt_orphaned_tasks: true` to `Disk.new`,
  because the keyword is required. What they check does not change.

## Result

- Implementation PR:
