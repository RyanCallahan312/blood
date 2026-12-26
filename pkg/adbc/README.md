# adbc

[ADBC](https://arrow.apache.org/adbc/) 1.1.0 for Blood, with a MySQL driver over
[`pkg/mysql_adbc`](../mysql_adbc/README.md). That page covers connecting, types and the state of Blood's TLS.

| Package | Holds |
| --- | --- |
| `adbc` | Statuses, errors and option names. |
| `adbc.mysql` | Database, connection and statement for Blood callers, and everything specific to MySQL. |
| `adbc.cabi` | The C ABI, over [`arrow.cabi`](../arrow/cabi/README.md). The only package here with `std.Unsafe`, and it does nothing else. |

## Build and load

```sh
blood build adbc.cabi --emit cdylib -o libadbc_driver_mysql.dylib
```

```python
import adbc_driver_manager.dbapi as dbapi
uri = "mysql://reader:secret@db.example/sales?tls_ca_file=/etc/ca.pem"
with dbapi.connect(driver="./libadbc_driver_mysql.dylib", db_kwargs={"uri": uri}, autocommit=True) as conn:
    with conn.cursor() as cur:
        cur.execute("SELECT id, price FROM item WHERE id > ?", parameters=(10,))
        for batch in cur.fetch_record_batch(): ...
```

The library exports `AdbcDriverInit` for ADBC 1.0.0 and 1.1.0. Once loaded it stays loaded until the process
ends, even if the program unloads it: Blood runs a function in it as each thread that used it exits.

## Options

| Option | On | Meaning |
| --- | --- | --- |
| `uri`, `username`, `password` | database | As in ADBC. |
| `adbc.mysql.<name>` | database | Any URI option of `pkg/mysql_adbc`, such as `adbc.mysql.tls_ca_file`. |
| `adbc.mysql.batch_rows` | all | Rows per batch, 10,000 by default. |
| `adbc.mysql.timeout_ms` | all | Time for a query and its rows, or for its schema alone. 0, the default, is no limit. |
| `adbc.mysql.invalid_dates` | all | `error` (default) or `null`. |
| `adbc.mysql.decimals` | all | `float64` (default) or `decimal128`, which is exact. |
| `adbc.connection.autocommit`, `.readonly`, `.catalog`, `.transaction.isolation_level` | connection | As in ADBC. A catalog is a MySQL database. |

## Behaviour to know

- One result can be open per connection. Another statement is refused until the first result is read
  to its end or released. Use one connection per thread for parallel reads.
- Without an output stream, a SELECT is read to its end and its rows are dropped, so an error after the
  first row still fails the call.
- Releasing a stream early stops its query and keeps the session, unless the server had already failed
  the query. The connection is then unusable, so that a rolled-back transaction can't be committed.
- Batches already handed out stay valid until they are released, even after the connection is gone.
- Cancelling works from any thread. `StatementCancel` stops only its own statement, and
  `ConnectionCancel` whatever the connection is running. With nothing to stop, both answer
  `ADBC_STATUS_INVALID_STATE`, so a cancel that came too early can be told from one that worked.
- A cancelled result that had begun leaves the connection unusable.
- If the driver traps while running a query or reading a result, it closes the socket and poller and asks the
  server to end that session. Later calls report that the connection was lost. Releasing an unread result
  can also take this path, even though the release callback has no status to return.

## Browsing

`GetObjects` shows each MySQL database as a catalog holding one schema with an empty name. Table types are
`BASE TABLE`, `VIEW` and `SYSTEM VIEW`; the filter also takes `TABLE` for `BASE TABLE`. Name filters are
`LIKE` patterns. Primary, unique, foreign and check constraints are listed, though MySQL doesn't say which columns a
check uses. The ODBC type codes are NULL, and so is `xdbc_datetime_sub`; `xdbc_type_name` has MySQL's own name.

It asks `INFORMATION_SCHEMA`, which shows only what the user may see and no temporary tables. A filter saves
the server a lot of work where there are many tables.

## Not implemented

These answer `ADBC_STATUS_NOT_IMPLEMENTED`: bulk ingest, Substrait, partitioned execution, statistics,
`GetParameterSchema`, a SELECT over several rows of parameters, and parameters that are half floats or
timestamps with a time zone.

## Conformance

The [ADBC driver validation suite](https://github.com/adbc-drivers/validation), with expected types
changed to the documented mapping, gives the same result on MySQL 8.0.32 and 8.4.10, with `DECIMAL` as
`float64` and as `decimal128`: 277 passed, 2 failed, 8 failed as expected, 66 skipped.

| Outcome | Cases | Reason |
| --- | --- | --- |
| Failed | `test_get_info_arrow_version` | `pkg/arrow` has no version of its own to report. |
| Failed | `test_parameter_execute` | A SELECT over several rows of parameters. |
| Expected | `timestamptz` parameters (4) | A `DATETIME` has no zone to compare one with, so they are refused. |
| Expected | `time_ns`, `timestamp_ns` parameters | The values are finer than a microsecond: refused, not rounded. |
| Expected | `float16` parameters | Not implemented. |
| Expected | `test_parameter_schema` | `GetParameterSchema` is not implemented. |
| Skipped | `uint64` (5) | Values above the `int64` maximum, which must be errors here. Tested separately. |
| Skipped | Ingest (58) | Out of scope. |
| Skipped | Statistics, and setting the current schema (3) | Out of scope, or MySQL has no such thing. |

Changed types: `FLOAT` is `float64`, `DECIMAL` is `float64` or `decimal128` where the suite wants
`decimal64`, every integer is `int64`, times are in
microseconds with no zone, and JSON is plain text.
