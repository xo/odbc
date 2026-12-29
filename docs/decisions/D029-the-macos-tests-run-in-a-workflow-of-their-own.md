# D29. The macOS tests run in a workflow of their own

Status: Decided, amends D3, and amends D21.

The macOS job is in `.github/workflows/macos.yml`. It runs every night and when a person starts it by hand. It does not run on a push or a pull request. On those, the unit job of `test.yml` vets and builds the code for macOS on Linux, for `arm64` and `amd64`.

## Reason

A macOS runner is often not available on GitHub, and that must not fail the Test workflow. The nightly runs of 18, 22 and 23 December 2026 failed, and the only jobs that did not pass were macOS jobs. GitHub canceled them after about 15 minutes, and no step of them failed.

## The runners

The maintainer decided on 26 December 2026 that macOS jobs use the runner `macos-15-intel`, because GitHub is always short of arm64 macOS runners. The first run of `macos.yml`, on 25 December 2026, had two arm64 jobs. GitHub canceled both after 15 minutes, and no step of them failed.

D31 says what is tested against a database there.

An Intel runner is not always free either. The nightly runs of 26, 27 and 28 December 2026 passed. On 29 December 2026, one of the two jobs got no runner in 15 minutes, and GitHub canceled it before its first step. The other job got a runner in 4 seconds. So there are two changes:

- `macos.yml` has one job and not two, so a run needs one runner. The unit tests run first and then the tests that need a database.
- `.github/workflows/macos-retry.yml` starts the run again when the job got no runner. It waits 10 minutes before each try and stops after three. It looks at the steps of the job. If a step ran, it does nothing, so a build or a test that fails stays red.

## Rejected

- A new run of the failed jobs only. The documents of GitHub do not say that this includes a canceled job. With one job, a new run of everything is the same.
- `continue-on-error` on the macOS jobs in `test.yml`. It is for a job that fails, and GitHub canceled these. This project did not test whether the run then passes.
- `timeout-minutes` as the only change. The time starts when a job gets a runner, so it does not limit the wait for one. The macOS job has it as a limit on a job that hangs.
- A workflow that a person starts by hand and that never runs at night, as `dbfwd` has. This driver loads a system library, so a new release of macOS or of a Homebrew package can break it with no change here.

## Consequence

A push can pass while the driver is broken on macOS, because a build does not load the driver manager. Before a release, and after a change to the code that loads or calls the driver manager, start `macos.yml` by hand and wait for it to pass (D3).

The macOS workflow itself can still fail at night when no runner is free for any of the four attempts. The retry workflow has the permission `actions: write`, and no other workflow has it. The version of the DuckDB driver is in `test.yml` and `macos.yml`, and the two must be the same.
