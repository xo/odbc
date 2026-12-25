# Backlog

This document lists work that is known and not done, and the questions that
are open for the maintainer. A decision is not a backlog item. It goes in
[`decisions/`](decisions/README.md). When an item here is done, delete it, and
record in `decisions/` anything that was decided on the way.

## Questions for the maintainer

- What does the macOS database job test on the runner `macos-15-intel` (D29)?
  Homebrew has no Intel package of PostgreSQL, MariaDB or their ODBC drivers for
  macOS 15. To compile the servers and what they need in each run is slow, and
  nobody measured it. One way is to test PostgreSQL from a prebuilt archive, SQLite and DuckDB
  there, and MariaDB on the macOS machine of the maintainers. Until this is
  decided, the job waits for an arm64 runner and the nightly run can fail.

## Work

### Tests

- Add the types that the round trip does not cover yet. They are a literal for
  binary values, SQL Server `datetimeoffset`, the SQL Server variant type, and
  an interval.
- Run `dbimptest.TypeTable` and `InterfaceTable` to write the type table and the
  interface table into `docs/`.
- Write a contract test and a fuzz test for `ParseDSN`.

### Driver

- Read the id of an insert for SQL Server and PostgreSQL. The way is a change to
  the statement, as in `OUTPUT inserted.id` or `RETURNING id`, which the driver
  does not rewrite (D27).

- Make `WithReadonly` work for a database that has a statement for it, chosen by
  the name the database reports (D22).
- Report `driver.ErrBadConn` only when a statement did not reach the server.
  `ResetSession` and `Ping` return it today, and nothing else does.
- Read a PostgreSQL `timestamptz` with its zone. `psqlODBC` reports it as a
  timestamp with no zone.

### Known limits

- The SQLite ODBC driver answers a `VALUES` statement with `SQL_NO_DATA` when it
  executes, though the statement has a result. The driver manager then takes the
  statement for one with no result, and describing a column fails with
  `HY010`. `select * from (values (1))` works. This is a fault of the SQLite ODBC
  driver, and `odbc` cannot work around it.

- MariaDB Connector/ODBC before 3.2 lists no primary key of a MySQL 8 or later
  table, because it compares `COLUMN_KEY` with the text `pri` and MySQL compares
  it case sensitively. The Ubuntu package is 3.1.15. `TestCatalog` logs it.

- The SQLite ODBC driver converts the text of a statement to a narrow string. On
  macOS and in a container with no locale it cuts each character to its low
  byte, so non-ASCII text in a literal is wrong. An argument is fine, and the
  runner of CI converts it correctly. The round trip test skips that case.
- A manager of 4 bytes (`iODBC`) works, but the Homebrew database drivers are
  built for `unixODBC` and read its text wrongly (D20). Test with a driver built
  for `iODBC` if one exists.

### CI

- Check the license of the Microsoft ODBC driver. The Linux job installs it with
  `ACCEPT_EULA=Y`, which accepts the terms for the project (D21).
- Test a database through the MySQL Connector/ODBC of Oracle, which the tests do
  not run (D14).
- Test on Apple silicon with MacPorts. The CI job uses Homebrew.
