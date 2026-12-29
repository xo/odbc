# D31. The macOS database job runs on Intel without MariaDB

Status: Decided, and amends D21.

The job of `.github/workflows/macos.yml` runs on `macos-15-intel`. It runs the unit tests, and it tests PostgreSQL, SQLite and DuckDB. The maintainer decided this on 26 December 2026.

## Reason

GitHub is always short of arm64 macOS runners (D29), and the job took its servers and drivers from Homebrew. Homebrew has no Intel package of PostgreSQL, MariaDB or their ODBC drivers for macOS 15.

## Where the parts come from

- PostgreSQL is an archive of the project `theseus-rs/postgresql-binaries`. The archive also has the client library that the ODBC driver needs.
- The job builds `unixODBC`, SQLite, `psqlODBC` and the SQLite ODBC driver from source.
- DuckDB is the driver from its own releases, as before.

The job compares the SHA-256 of each download before it uses it. Homebrew gives only the tools that make the `configure` script of `psqlODBC`.

## Rejected

- A build of the PostgreSQL and MariaDB servers in each run. It is slow, and it tests the same driver code.
- The archive of EnterpriseDB. It is about 450 MB, and the one above is about 90 MB.
- No database job on macOS. The part that differs between systems is the load of the driver manager and the calls into it, and a push does not test that on macOS.

## Consequence

CI does not test MariaDB or MySQL on macOS. Test them on the macOS machine of the maintainers before a release, as `docs/PROGRESS.md` describes. CI tests both on Linux, and MySQL on Windows.

No test runs on Apple silicon. The Linux job of CI vets and builds the code for it.
