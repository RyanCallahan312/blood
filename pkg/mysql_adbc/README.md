# mysql_adbc

Reads MySQL 8 into Arrow, in pure Blood: it decodes the protocol straight into record batches, with no
C library, no FFI and no `std.Unsafe`. [`pkg/adbc`](../adbc/README.md) makes an ADBC driver of it. It is
not a general MySQL client: it has no connection pool and no `sql.Db` adapter.

> [!WARNING]
> TLS and authentication use Blood's own [`pkg/tls`](../tls/README.md) and `std.crypto`, which are
> pre-alpha and unaudited.

## Use

```blood
let conn = mysql_adbc.Conn.connect(mysql_adbc.Config.from_uri("mysql://reader:secret@db.example/sales?tls_ca_file=/etc/ca.pem")?)?
defer conn.close()
let _ = conn.run("SET NAMES utf8mb4, SESSION transaction_read_only = ON")?
let _ = conn.run("START TRANSACTION WITH CONSISTENT SNAPSHOT, READ ONLY")?
let _ = conn.query("SELECT id, price FROM item WHERE day >= ?", [.Text("2024-01-01")], mysql_adbc.QueryOptions {})?
while conn.next_batch()? is .Some(batch) { use_rows(batch) }
```

Callers provide `mysql_adbc.Host`. Each `run` reports its own error. [`example/`](example/main.blood) is
a small program that writes a query's result as an Arrow IPC stream. It collects the batches before
encoding them. For bounded memory, process each batch inside the loop above.

## Connecting

`mysql://user:password@host:port/database?option=value`, or `mysql://user@(/path/to/socket)/database`
for a Unix socket. Percent-escape reserved characters.

| Option | Default | Meaning |
| --- | --- | --- |
| `tls` | `required`, or `disabled` for `@(/path)` | `required` always checks the certificate chain and the host name. There is no unverified mode and no fallback to plaintext. |
| `tls_ca_file` | system roots | PEM trust anchors. |
| `tls_server_name` | the host | The name the certificate must carry. |
| `socket` | | A Unix socket path. Unlike `@(/path)`, it leaves `tls` as it is. |
| `compression` | `none` | `zlib` or `zstd`. |
| `server_public_key_file` | | The server's RSA public key, for full authentication on plain TCP. |
| `connect_timeout_ms` | `10000` | Dialling, TLS and authentication together. See the note on names below. |
| `max_packet_bytes` | 1 GiB | The largest row accepted. |
| `expose_server_messages` | `false` | Adds MySQL's own error text, which can quote SQL and names. |

Only `caching_sha2_password` is supported. A password is never sent in clear over TCP: when the
server wants full authentication without TLS, `server_public_key_file` is needed, and without it the
connection fails.

## Types

| MySQL | Arrow |
| --- | --- |
| Every integer type, `BOOL`, `YEAR` | `int64`. An unsigned value that doesn't fit is an error. |
| `FLOAT` | `float64` of the decimal text MySQL prints. |
| `DECIMAL` | `float64` of the same, or with `decimals: .Decimal128`, an exact `decimal128` of the column's own precision and scale. |
| `DOUBLE` | `float64`, bit for bit. |
| `CHAR`, `VARCHAR`, `TEXT`, `ENUM`, `SET`, `JSON` | `utf8` |
| `BINARY`, `VARBINARY`, `BLOB`, `BIT`, `GEOMETRY`, `VECTOR` | `binary` |
| `DATE` | `date32` |
| `DATETIME`, `TIMESTAMP` | `timestamp[us]` with no time zone. `TIMESTAMP` is in the session's `time_zone`. |
| `TIME` | `time64[us]`. A value outside one day is an error. |

**By default `DECIMAL` becomes `float64`, so more than about 15 digits are rounded.** `QueryOptions.decimals`
changes that. A column of over 38 digits is then given 38, and a value that needs more is an error.

Dates that aren't on the calendar, such as `0000-00-00`, are errors unless `invalid_dates` is
`.Null`. Every field is nullable, and a result with no rows still has its full schema.

Parameters can be NULL, integers, doubles, decimals, text, bytes, dates, datetimes and times. They travel
beside the statement, never inside it, so no `sql_mode` can turn one into SQL.

## Behaviour to know

- Rows keep the server's order. Every batch but the last has exactly `batch_rows` rows (10,000).
- A result cut short always fails and never looks finished. After that, or after any I/O failure, the
  connection answers only `Error.Broken`. It never reconnects, since a new session has a new snapshot.
- `QueryOptions.timeout_ms` and `Canceller.cancel` stop the query on the server too, over a second
  connection to the same address. Behind a load balancer, that connection may reach another server,
  where the same number is someone else's session: connect to one server directly.
- `Canceller.cancel` stops the query that is running now, however early it arrives, and never a later
  one. It fails with `Error.State` when nothing is running. `cancel_tagged` also requires the query to
  carry a given `QueryOptions.tag`. MySQL ends an interrupted `SLEEP` as if it had succeeded; here that
  is still `Error.Cancelled`.
- The system's name lookup can't be interrupted. One that outlasts `connect_timeout_ms` fails with
  `Error.Timeout`, but only once the system answers. Give an IP address where that matters.
- `describe` with a nonzero `QueryOptions.tag` leaves one prepared statement on the connection.
  Consecutive executions with the same tag, SQL and parameter types reuse it. A different command
  closes it; ending the session releases it too. Result columns are read anew on every execution.
- A statement the server asks to have prepared again (error 1615, after a table changed under it) is sent
  once more before any result. A `CALL` may have done part of its work, so the driver never retries one
  or a statement starting with a comment that could hide one.
- `finish` gives up a result early and keeps the session and its snapshot.
- Errors carry MySQL's code and SQLSTATE, and leave out credentials, SQL and addresses.
- `Config` and `Canceller` hold the password in memory.

## Not supported

Client certificates (refused, not ignored), `LOCAL INFILE` (refused), other authentication plugins,
several results from one statement, and servers older than MySQL 8.

Evidence and reasoning are in [DECISIONS.md](DECISIONS.md).
