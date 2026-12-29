# Progress

This file records where the work stands, so that a session that ends or
crashes can resume. Update it when a piece of work starts or ends. Work that
is known and not done goes in [`BACKLOG.md`](BACKLOG.md), and a decision goes
in [`decisions/`](decisions/README.md).

## Where the work stands

The tests passed on GitHub for all three systems on 24 December 2026 (D21), with
the databases that each runner holds. The macOS jobs then moved to a workflow of
their own, `macos.yml`, which runs every night and by hand (D29). On its first
run, on 25 December 2026, GitHub canceled both jobs because it had no arm64
runner. The workflow now uses an Intel runner (D31), and the nightly runs of 26, 27
and 28 December 2026 passed. On 29 December 2026 one of its two jobs got no runner.
The workflow now has one job, and `macos-retry.yml` starts it again when it gets no
runner. That workflow did not run on GitHub yet.

The `test` module also passes on a developer machine. On Linux it passes against
all six databases, on Windows 11 against five, and on macOS against PostgreSQL,
MariaDB, MySQL, SQLite and DuckDB.

| System | Passes against |
| --- | --- |
| Linux | PostgreSQL, MariaDB, MySQL, SQL Server, SQLite and DuckDB |
| Windows | PostgreSQL, MySQL, SQLite and DuckDB in CI, and MariaDB in an earlier VM |
| macOS | PostgreSQL, SQLite and DuckDB in CI (D31), and MariaDB and MySQL in the VM |

SQL Server is tested on Linux only (D13).

The driver has the options of D22, the tools of D23 and the block fetch, catalog
and location of D24. It also has the credential errors of D25 and the optional
interfaces of D27. The newest release is v0.4.3, of 16 December 2026. The FAQ of
the README explains a crash that happens in a program that links `go-sqlite3` and
DuckDB.

Next: see [`BACKLOG.md`](BACKLOG.md).

## Running the tests here

Start the servers with `dbrun` from `dbmeta` and set one variable for each
database. The tests skip a database whose variable is empty.

```bash
cd ../dbmeta/test && DBMETA_OWNER_NAME=odbc go run ./cmd/dbrun start postgres mariadb mysql sqlserver
```

Run `go test ./...` in the `test` directory. Each database has three variables,
and the first one that is set wins. `ODBC_POSTGRES`, `ODBC_MARIADB`, `ODBC_MYSQL`,
`ODBC_SQLSERVER`, `ODBC_SQLITE` and `ODBC_DUCKDB` each hold a data source name for
the driver. It names the driver library with the `driver` key, as in
`odbc+PostgreSQL+Unicode://postgres:pass@127.0.0.1:55009/postgres?driver=/usr/lib/psqlodbcw.so`.
The same names with `_URL` hold the URL that `dbrun` prints, and with `_DRIVER`
they hold the name or the path of the ODBC driver. CI uses those two. See
`dsnOf` in `test/product_test.go`.
`dbrun dsn <name>` prints the host, port and password.

## Running the tests on Windows and macOS

The maintainers have virtual machines for macOS 15 and Windows 11 on an Incus
server. These replace the Podman machines of the `vm` repository.

The macOS machine takes ssh as `ssh macos15` from the development machines. All
sessions share it, so follow these rules:

- Work only in `~/work/odbc`, and delete that folder when you finish.
- Do not install software, change a setting or restart the machine without asking
  the maintainer.
- Do not report Apple silicon as tested. The machine is Intel. CI vets and builds
  the code for Apple silicon on Linux, and that runs no test (D29).

Build the tests on Linux and copy them over, so that the machine downloads no
module. The unit tests read the documents, so copy the repository too:

```bash
export GOOS=darwin GOARCH=amd64 CGO_ENABLED=0
go test -c -o /tmp/odbc.test . && (cd test && go test -c -o /tmp/integration.test .)
```

Run `odbc.test` in the root of the copy and `integration.test` in its `test`
directory. For Windows, build with `GOOS=windows`.

The tests passed on both machines on 25 December 2026, against PostgreSQL,
MariaDB, MySQL, SQLite and DuckDB. SQL Server was not tested there.

The macOS machine has no ODBC driver manager and no database drivers. Build them
from source into `~/work/odbc/prefix`, and set `DYLD_LIBRARY_PATH` to its `lib`
folder. A copy of that build is in `~/.cache/odbc-test/macos-x86_64.tgz` on the
development machine that ran the tests. The paths in it are absolute, so extract
it in `~/work/odbc`. Two things went wrong in the first build:

- The SQLite ODBC driver must link the SQLite of MacPorts. The SQLite of macOS has
  no function to load an extension, and the driver then crashes when it connects.
  `isql` crashes in the same way.
- A run through forwarded ports takes about three minutes. If the connection ends
  before that, the rest of the tests fail with "Connection refused".

The Windows machine belongs to the `hail` project. Ask that project before you
start it. It takes a snapshot, because the driver manager of Windows needs
installed drivers, and it restores the snapshot after the tests.

A virtual machine cannot reach the ports of the `dbrun` containers. Forward each
port with `ssh -R`, as in `ssh -fN -R 55009:127.0.0.1:55009 macos15`. The machine
then sees the server on its own 127.0.0.1.

## Notes for the next session

- The peer sessions `dbmeta` and `dbimp` gave the set up and the layout. The
  model survey of ODBC drivers by database mostly failed, so D10 records
  the choice of the maintainer and not a measurement.
- DuckDB has no Arch package. Its driver is a zip on the GitHub releases of
  `duckdb/duckdb-odbc`, and the tests ran it from `~/.cache/odbc-test/duckdb`.
  On Windows it needs `odbc_install.exe /CI /Install`, because the driver manager
  there takes a registered name and not a path.
