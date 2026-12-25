# D29. The macOS tests run in a workflow of their own

Status: Decided, amends D3, and amends D21.

The two macOS jobs are in `.github/workflows/macos.yml`. It runs every night and when a person starts it by hand. It does not run on a push or a pull request. On those, the unit job of `test.yml` vets and builds the code for macOS on Linux, for `arm64` and `amd64`.

## Reason

A macOS runner is often not available on GitHub, and that must not fail the Test workflow. The nightly runs of 18, 22 and 23 December 2026 failed, and the only jobs that did not pass were macOS jobs. GitHub canceled them after about 15 minutes, and no step of them failed.

## The runners

The maintainer decided on 26 December 2026 that macOS jobs use the runner `macos-15-intel`, because GitHub is always short of arm64 macOS runners. The first run of `macos.yml`, on 25 December 2026, had two arm64 jobs. GitHub canceled both after 15 minutes, and no step of them failed.

The unit job uses `macos-15-intel`. The database job still uses `macos-latest`, which is arm64. Homebrew has no Intel package of PostgreSQL, MariaDB or their ODBC drivers for macOS 15, so the job has to compile them. `docs/BACKLOG.md` holds the question of what it tests on Intel.

## Rejected

- `continue-on-error` on the macOS jobs in `test.yml`. It is for a job that fails, and GitHub canceled these. This project did not test whether the run then passes.
- `timeout-minutes` as the only change. The time starts when a job gets a runner, so it does not limit the wait for one. The macOS jobs have it as a limit on a job that hangs.
- A workflow that a person starts by hand and that never runs at night, as `dbfwd` has. This driver loads a system library, so a new release of macOS or of a Homebrew package can break it with no change here.

## Consequence

A push can pass while the driver is broken on macOS, because a build does not load the driver manager. Before a release, and after a change to the code that loads or calls the driver manager, start `macos.yml` by hand and wait for it to pass (D3).

The macOS workflow itself can still fail at night when no runner is free. The version of the DuckDB driver is in both workflows, and the two must be the same.
