# Decisions

Status: normative for `pkg/mysql_adbc`, `pkg/adbc` and `pkg/arrow/cabi`. Evidence comes from MySQL 8.0.32 and 8.4.10.

## Spikes

| Question | Result |
| --- | --- |
| Can Blood export the ADBC C ABI? | Yes. A standard driver manager loaded a Blood `cdylib` through `AdbcDriverInit` and read a stream. |
| Does `pkg/tls` complete a verified MySQL handshake? | Yes on both versions. An unknown issuer and a wrong host name are both refused. |
| Is there RSA for full `caching_sha2_password`? | Not in `std.crypto`. `pkg/tls` had the constant-time power and the key reader, so OAEP-SHA1 encryption was added there. |
| Can the binary protocol give `FLOAT` the value MySQL prints? | Yes. See below. |

## Values come over the binary protocol

Text loses bits. On 200,000 rows, the text of a `DOUBLE` differs from its binary value whenever the
column has declared decimals: `DOUBLE(20,3)`, `SUM` and `AVG` over a `FLOAT(12,3)` (183,286 of
200,000 averages). Binary `DOUBLE` is exact.

`FLOAT` is the reverse: the binary `f32` widened to `f64` is not the number MySQL prints. Rounding
the exact `f32` half to even, to 6 significant digits, or to D decimals for `FLOAT(M,D)`, matched
MySQL's text on every row of both versions. `float_text.blood` does that.

Binary also means bound parameters travel beside the statement, never inside it, so no quoting rule
or `NO_BACKSLASH_ESCAPES` setting can turn a value into SQL.

## The server's RSA key comes from a file

MySQL will send its key on request, but a client that takes it over an unencrypted connection gives
the password to anyone in the middle. The driver never asks. `server_public_key_file` supplies it.

## The C boundary is two packages

C allocates the ADBC and Arrow structs, so the code that fills them needs `std.Unsafe`. The Arrow half,
`arrow.cabi`, has nothing to do with ADBC or MySQL, so any other library can use it. `adbc.cabi` is the rest.
Two traps for anyone writing an export:

- A NULL passed to a `std.ffi.MutPtr` parameter made a `@c_fn` answer 0, which means OK, without
  running. Pointers C may leave NULL are declared `u64` and checked.
- An export that traps also answers 0. Bodies run in an inner export that answers 1 on success, and
  anything else becomes an error.

The standalone build on Blood 0.0.24 permits raw pointer access in a local FFI package but refuses `std.Unsafe` in a fetched
dependency. Approving FFI and all seven Arrow callbacks lets `blood pkg lock` finish, but `blood check`
still refuses the dependency. Build the C interfaces as local workspace members. The protocol and
the Blood ADBC API need no such access.

## A failure inside the driver costs one connection

A trap skips cleanup. The server may keep a transaction and its locks, and closing the connection can
wait for a call that will never return. The driver keeps the socket descriptor, a handle to the poller and
a way to send `KILL` outside the session. Only the thread that claimed the session can mark it lost. That
thread closes the socket and poller, then asks the server to end the session. Other connections can go on.

Closing just the socket leaked one descriptor per trap. The poller now lives in its own handle, borrowed
only while waiting for I/O. In the live regression, 20 forced failures during execution and fetching leave
the open descriptor count unchanged. A separate test forces a failure while releasing an unread result.

## The library stays loaded

Blood registers a function to run as each thread that used it exits. If the program has unloaded the library
by then, the thread jumps into memory that is gone. On Linux that crashed the process. `AdbcDriverInit`
therefore reopens the library with `RTLD_NODELETE`, as Blood's own SQLite build does.

## The name says what it is for

The package is `mysql_adbc`, not `mysql`, because its one job is reading MySQL into Arrow. That leaves `mysql` for a
general client that returns rows of values and serves `sql.Db`.

## Smaller choices

| Choice | Why |
| --- | --- |
| Every field is nullable | MySQL's NOT NULL flag describes the source column, not what an outer join makes of it. |
| `DECIMAL` is `float64` unless asked for `decimal128` | It is what plotting and statistics want, and it was the first version's answer. Exactness is one option away. |
| A `DECIMAL` wider than 38 digits is declared as 38, and a value that needs more fails | Such columns are mostly sums, whose declared width is far more than their values use. `pkg/arrow` has no `decimal256`. |
| Retry error 1615 once before a result, except for `CALL` or a leading comment | A procedure can raise it after making changes. Even an executable comment could hide a call. |
| `GetObjects` leaves the ODBC type codes NULL | They would be guesses: MySQL has no such codes, and `xdbc_type_name` has its own name. |
| `TIME` is `time64[us]`, and fails outside one day | Matches the reference driver. Arrow's type is a time of day; MySQL's is a duration to 838 hours. |
| `BIT`, `GEOMETRY` and `VECTOR` are Binary; `JSON`, `ENUM` and `SET` are Utf8 | The bytes MySQL sends, unchanged. |
| A failed or closed session sends `KILL` on a second connection; cancelling and `finish` send `KILL QUERY` | Closing a socket does not stop a query that isn't writing to it, and `KILL QUERY` does not wake one blocked writing to a dead network. |
| `KILL QUERY` dials the address the session used | A host name can answer with another server, where the same number belongs to someone else's session. A load balancer can still do that, which the README says. |
| A cancel marks the operation, then repeats `KILL QUERY` until the server has begun to answer | MySQL ignores the command between two others and still answers `OK`, so one sent early was lost while claiming success. |
| An operation ends only when every `KILL` sent for it is answered | A late one would otherwise hit the next query. If one is never answered, the session takes no other query. |
| `finish` keeps the session; a failure mid-result does not | After `KILL QUERY` the rest of the result is read and dropped, so the snapshot survives. |
| Info, time and string-like parameters go beyond the minimum | Tools ask a driver its name, and Arrow producers hand over views and dictionaries where they mean strings. |
| `pkg/arrow`'s version is not reported | It has none, and an invented one would mislead. |
| Requests are sent in uncompressed frames | The protocol allows it, and they are tiny. |

## Speed

Earlier baseline, before the v0.3.0 changes: 2,000,000 rows of 13 columns (integers, `FLOAT`, `DOUBLE`, `DECIMAL`, text, dates), read
into Arrow over plain TCP. Medians of 15 runs, alternating clients, against MySQL in Docker on an
18-core Mac that was busy with other work.

| Server | Connections | This client | ConnectorX 0.4.6 | Client CPU | Peak memory |
| --- | --- | --- | --- | --- | --- |
| 8.0.32 | 1 | 2.46M rows/s | 2.33M | 0.25 s vs 0.69 s | 379 MB vs 355 MB |
| 8.0.32 | 8 | 2.82M | 2.55M | 0.25 s vs 1.01 s | 382 MB vs 392 MB |
| 8.0.32 | 32 | 2.67M | 2.41M | 0.29 s vs 1.12 s | 396 MB vs 500 MB |
| 8.4.10 | 1 | 1.89M | 1.89M | 0.26 s vs 0.72 s | 379 MB vs 354 MB |
| 8.4.10 | 8 | 2.59M | 2.58M | 0.26 s vs 1.01 s | 382 MB vs 392 MB |
| 8.4.10 | 32 | 2.73M | 2.43M | 0.29 s vs 1.11 s | 397 MB vs 500 MB |

Connector/Python's C extension, one run each on 8.4.10 with a thread per connection, read 0.40M rows/s
on 1 connection and 0.10M on 8 and on 32, using 5 s and then 51 s of CPU.

The server used about one core at every size, so more connections could not go much faster here.
Replaying one session's recorded bytes from local processes takes the server out of the way: 13.9M
rows/s on one connection, and 40M to 48M from 4 connections up. Eight separate client processes
levelled off in the same range (40M to 55M), so no lock is held per row.

Reading 20,000,000 rows over TLS batch by batch raised peak memory by 10 MB.

## Friction met in Blood

These belong in `pain` issues. The fork this was written in has GitHub Issues turned off, so they are
kept here until they can be filed.

- A NULL argument to a `std.ffi.MutPtr` parameter makes a `@c_fn` answer 0 without running.
- An export that traps answers 0, which many C APIs read as success.
- A `provide` of an `@indirect` service is refused in a `@c_fn`, so a plain callback has to call back
  into an `@export` that can hold `std.Unsafe`.
- Methods on a `priv` type don't resolve from another file of the same package, so those are free
  functions here.
- A `cdylib` can't be unloaded safely while a thread that has used it is alive
  ([#2472](https://github.com/anomalyco/blood/issues/2472)).
- `std.sys.Dns.resolve` takes no deadline, and a blocked thread can't be left behind, so a name lookup
  can outlast `connect_timeout_ms`.
- `std.sys.Unix` had no connect that doesn't block. `connect_nonblocking` was added for this client.
- A few small blocks (about 9 KB) are never freed after a `cdylib` is used. The amount stayed the same
  over 5,000 queries, 5,000 errors and 100 connections.
