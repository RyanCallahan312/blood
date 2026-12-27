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

The standalone workspace pins Blood 0.0.25. Running `blood pkg update` moved Arrow, LZ4,
TLS and TLS I/O to the release tag without changing their content hashes. The standalone
timings below used 0.0.24.

Blood 0.0.25 permits raw pointer access in a local FFI package but refuses `std.Unsafe` in a fetched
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

### Less work per batch and lookup

- **Reserve once and append.** Fixed-width columns used to be zeroed in full, then
  overwritten by index. Append each decoded value, writing zeroes only for NULLs.
  Repeated text offsets preserve empty and NULL slots. A short final batch scales its
  text reservation to the number of buffered rows. On the two-million-row read, cutting
  the spare text space from 1/8 to 1/16 saved 4.3 MiB with no extra growth. A second
  million-row mix of varying widths and sparse strings saved 4.7 MiB. At 1/24 both
  workloads started regrowing buffers more often.
- **Read a row from the front.** Check the NULL map once for all-present rows. Take
  short lengths from the first byte and use the full length reader for longer ones.
  For decimal128, read up to 19 digits directly when precision, scale and punctuation
  match. The general path still handles padding, extra leading zeroes, wide numbers
  and invalid input. Both date directions use the standard calendar.
- **Size short results from the inbox.** Once the first row arrives, walk only the
  packet headers already buffered, stopping at a batch, a split packet or an end
  marker. An end marker can reduce the reservation but cannot finish the result.
  In a 16-row profile, total allocation fell from 997.9 to 19.5 KiB. The 13 fixed
  buffers alone fell from 976.7 to 1.7 KiB. On plain sockets, count the retained
  packet prefix against the next read's space; otherwise a single leftover byte
  could double the 256 KiB receive buffer.
- **Reuse space, not answers.** Write commands into the connection's send buffer,
  filling the packet header last. Commands at least 16,777,215 bytes still go through
  the multi-packet writer. Clear and refill the field and decoder vectors on every
  execution. Even identical SQL can return different columns or use different decimal
  options. No previous value, type, NULL map or size estimate crosses that boundary.
- **Move streamed parameters.** Append each batch's converted parameter rows by
  moving the vector contents instead of cloning every row and its variable-width
  values. With two 5,000-row Arrow batches of integers and non-inline text, a
  standalone bind went from 40,028 requests and 4,208,290 bytes to 20,016 requests
  and 2,301,858 bytes. That probe covers binding only. Execution still snapshots
  the statement so cancellation and later binds don't wait for a network round trip.
- **Pay for compression only when used.** Keep the selected codec's scratch outside
  the session and allocate it on the first compressed frame. The in-tree connection
  shrank from 8,248 to 2,168 bytes on arm64. Compressed control reads also start at
  4 KiB. The fixed-size handshake scramble stays inline, and the proof goes straight
  into the reply buffer.
- **One C block per lent batch.** The same walk measures and then writes the pointer
  lists, array structs and realigned bitmaps. The last release frees that block and
  the batch, including when a consumer moves children to other threads. A single
  slot vector holds each loan, its reference count and the free list. Schema fields
  are written into their parent's final storage; their own allocations still outlive
  a moved field's parent. A failed loan fails the stream, including the next read.
  Import moves parsed fields into the schema and reads short C strings without
  a temporary heap buffer.

Compared with keeping separate vectors for batches, reference counts and free
slots, the single vector saves two heap requests on the first loan and needs no
allocation when returning a batch. The tradeoff is space for a free-list link in
each slot. Growing to 1,024 simultaneous loans took 245,832 versus 229,192 bytes
of cumulative Blood allocations in a synthetic test. Slots are reusable until
the lender closes. We kept a lender per stream so one large result doesn't set
the high-water mark for the whole connection.

On the same 13-column, two-million-row projection, the in-tree `blood profile` run
went from 3.998 to 2.796 billion instructions (median of three after one warm-up).
This measures the protocol client consuming Arrow batches, before C export. Inlining
the column decoder at its single call site accounted for the last 186 million instructions
saved. In a separate replay it reduced instructions by 6% both with and without NULLs.
Splitting the all-present and nullable loops instead cost extra instructions.

Separately, 100,000 synthetic 13-field schema exports and releases went from
300,000 temporary Blood allocations to zero; imports fell from 33 to one per
schema. The driver probes count the C blocks separately.

### After integrating the new Arrow layout

The [integrated in-tree driver](https://github.com/RyanCallahan312/blood/tree/c5e0be5092abd45d30309792a475c1b471cff4e0)
uses the updated `PrimitiveBuilder<T>` for catalog metadata. The [dev update](https://github.com/RyanCallahan312/blood/tree/c706b306aa33ae378f13e73eac094dc6f749efbf)
also changed the compiler, runtime and Arrow representation. Compare with the
[optimized build before integration](https://github.com/RyanCallahan312/blood/tree/e18665e2bb8c0ea2a3c50a61db9589967b4f947f)
from the five-driver trials below. This comparison measures the full update; it
cannot attribute a gain to one change.

Six rotating rounds each for timings and allocation probes. **Integrated / before
integration / Go v0.9.0**. Same host, SQL, exact decimals, MySQL 8.4.10 and plain TCP
as below. The runner verified types, values and nulls for two million rows × 13 columns
before each series. Medians across fresh processes, rounding requests to whole numbers.

| Workload | Wall s | CPU s | Peak MiB | Allocation requests |
| --- | ---: | ---: | ---: | ---: |
| stream ×1 | 1.078 / 1.086 / 1.967 | 0.204 / 0.240 / 2.367 | 78 / 77 / 105 | 3,878 / 3,878 / 67,783,728 |
| stream ×8 | 0.920 / 0.915 / 1.073 | 0.201 / 0.242 / 2.686 | 104 / 106 / 163 | 4,431 / 4,431 / 67,788,889 |
| stream ×32 | 0.898 / 0.912 / 1.083 | 0.235 / 0.276 / 2.984 | 190 / 192 / 349 | 6,783 / 6,783 / 67,813,406 |
| table ×1 | 1.071 / 1.034 / 1.872 | 0.229 / 0.262 / 1.970 | 354 / 354 / 769 | 3,884 / 3,884 / 67,783,950 |
| table ×8 | 1.006 / 0.983 / 1.122 | 0.227 / 0.263 / 2.664 | 355 / 356 / 754 | 4,455 / 4,455 / 67,789,144 |
| table ×32 | 0.922 / 0.910 / 1.118 | 0.252 / 0.292 / 3.216 | 375 / 374 / 758 | 6,815 / 6,815 / 67,813,720 |

The integrated build used 12–17% less scan CPU than the pre-integration build,
winning all 36 CPU pairs but only 20 wall-time pairs. Allocation counts matched.
A connection requested 9,523 / 9,547 / 21,440 bytes; 200 lookups requested
2,517,840 / 2,722,640 / 11,820,396 bytes. Lookup p50 was 261 / 264 / 651 µs,
p95 300 / 311 / 747 µs and p99 338 / 344 / 887 µs. The tails varied between
runs of the same binaries; compare only within a run.

Against Go the integrated build finished 36 of 36 scans faster, with 1.12–1.82×
median throughput, 88–92% less client CPU and 26–54% less peak process RSS.
[Method](https://github.com/RyanCallahan312/blood-adbc-mysql/blob/dd4a9fc0760a6e44e840dacbfd1fd522af505a6c/bench/README.md#in-tree-build-after-the-arrow-update) · [Timings](https://github.com/RyanCallahan312/blood-adbc-mysql/blob/dd4a9fc0760a6e44e840dacbfd1fd522af505a6c/bench/integrated-timings.jsonl) · [Allocations](https://github.com/RyanCallahan312/blood-adbc-mysql/blob/dd4a9fc0760a6e44e840dacbfd1fd522af505a6c/bench/integrated-allocations.jsonl)

### Layout changes against the previous builds and Go

We ran the [in-tree driver](https://github.com/RyanCallahan312/blood/tree/e18665e2bb8c0ea2a3c50a61db9589967b4f947f),
the [standalone driver](https://github.com/RyanCallahan312/blood-adbc-mysql/tree/48f390776b333fcfb869ff075d993162dd4ce4a4),
their previous builds from the comparison below, and
[Go v0.9.0](https://github.com/adbc-drivers/mysql/tree/daa1ac20d1708b24d892051a032671e3d379fb39/go)
on the same 18-core arm64 Mac. Before both measurements, all five matched on every Arrow
column's type, values and nulls for two million ordered synthetic rows × 13 columns,
including decimal128. Declared nullability and metadata can differ. MySQL 8.4.10, plain TCP,
10,000-row batches, ADBC driver manager 1.13.0 and PyArrow 27.0.0.

**Allocation requests.** Previous → new medians of four separate probe rounds, rounded to
whole numbers. Both Blood builds had the same request counts. Bytes are cumulative, not
peak memory. Totals include direct C requests plus runtime counters on the synchronous
caller threads for Blood and across the Go runtime for Go. The runtimes account for reuse
and small objects differently. These counts exclude Python, the driver manager and PyArrow.

| Workload | Blood requests | Go requests | In-tree bytes | Standalone bytes | Go bytes |
| --- | ---: | ---: | ---: | ---: | ---: |
| Open | 35 → 22 | 154 | 16,814 → 9,547 | 16,782 → 9,515 | 21,336 |
| 200 lookups | 17,620 → 9,220 | 147,354 | 5,474,240 → 2,722,640 | 5,167,040 → 2,517,840 | 11,827,928 |
| stream ×1 | 9,502 → 3,878 | 67,783,755 | 285,631,486 → 279,969,572 | 285,527,518 → 279,865,604 | 2,408,724,900 |
| stream ×8 | 10,223 → 4,431 | 67,788,888 | 295,853,730 → 288,435,914 | 295,738,786 → 288,320,970 | 2,409,225,532 |
| stream ×32 | 13,824 → 6,783 | 67,813,420 | 365,325,748 → 350,976,496 | 365,160,884 → 350,811,632 | 2,413,732,900 |
| table ×1 | 9,514 → 3,884 | 67,783,932 | 285,692,958 → 280,030,548 | 285,588,990 → 279,926,580 | 2,408,758,048 |
| table ×8 | 10,271 → 4,455 | 67,789,132 | 295,915,042 → 288,493,450 | 295,800,098 → 288,378,506 | 2,409,273,992 |
| table ×32 | 13,856 → 6,815 | 67,813,724 | 365,358,772 → 351,009,520 | 365,193,908 → 350,844,656 | 2,413,786,020 |

**Client work.** Previous → new, ten fresh-process rounds in rotating order, with
uninstrumented libraries. Median client CPU fell 18–22% in-tree and 19–23%
standalone. All clients shared the database and host.

| Workload | In-tree wall s | Standalone wall s | In-tree CPU s | Standalone CPU s |
| --- | ---: | ---: | ---: | ---: |
| stream ×1 | 1.120 → 1.107 | 1.094 → 1.078 | 0.296 → 0.231 | 0.291 → 0.225 |
| stream ×8 | 1.000 → 1.009 | 0.997 → 1.006 | 0.303 → 0.236 | 0.303 → 0.233 |
| stream ×32 | 0.964 → 0.963 | 0.968 → 0.974 | 0.338 → 0.270 | 0.340 → 0.267 |
| table ×1 | 1.093 → 1.103 | 1.117 → 1.086 | 0.311 → 0.252 | 0.313 → 0.247 |
| table ×8 | 1.015 → 1.016 | 1.012 → 1.016 | 0.322 → 0.259 | 0.322 → 0.255 |
| table ×32 | 0.971 → 1.002 | 0.994 → 0.970 | 0.351 → 0.289 | 0.354 → 0.287 |

Both builds used less CPU than their predecessors in all 60 paired scans. That did not
consistently shorten the wait for results: the in-tree build finished 31 of 60 sooner,
standalone 34 of 60. Median wall times ranged from 2.7% faster to 3.1% slower across
the two builds. Median peak RSS changed by at most 2%. Most allocated bytes still
hold the values themselves; removing bookkeeping saves more requests than bytes.

**Lookups.** The table pools all 50 fresh-process rounds: the ten above plus
[40 lookup-only rounds](https://github.com/RyanCallahan312/blood-adbc-mysql/blob/88654f96141cb952181eb5aec96d9200ceae86ed/bench/layout-lookups.jsonl).
As with the scan comparison, arrows show previous → new.

| Single connection | In-tree | Standalone | Go |
| --- | ---: | ---: | ---: |
| First open, ms | 2.47 → 2.47 | 2.48 → 2.49 | 7.34 |
| Lookup p50, µs | 287 → 279 | 277 → 275 | 705 |
| Lookup p95, µs | 467 → 515 | 396 → 424 | 1,233 |
| Lookup p99, µs | 1,658 → 1,592 | 1,193 → 1,472 | 2,164 |
| CPU for 200 lookups, ms | 16.4 → 15.8 | 15.3 → 15.0 | 232.7 |

Each process warmed up with 20 parameterized primary-key lookups, then ran 200 more.
The table gives medians of the per-process percentiles. The first open is timed separately.

The first ten rounds showed a higher p95 and p99 on both new builds. In the next
40 rounds both percentiles fell in-tree and rose standalone, relative to the previous
builds. Across all 50 rounds standalone p99 was higher even though it won 25 of 50
pairs. To compare requests closer together in time, we also rotated all five drivers
on **each key** with the connections open. Across 20 windows of 1,000 measured
lookups per driver, median p99 went from 1,820 to 1,859 µs in-tree and 1,863 to
1,816 µs standalone. These trials don't show a consistent tail-latency improvement.
[Interleaved observations](https://github.com/RyanCallahan312/blood-adbc-mysql/blob/88654f96141cb952181eb5aec96d9200ceae86ed/bench/layout-interleaved.jsonl)

**Optimized in-tree / standalone / Go, before the dev update.** Throughput is rows divided by median wall time.
Peak RSS covers the client process. First batch includes setup and is the first worker
to return rows. Streaming releases batches as it goes; table mode retains the full result.

| Workload | M rows/s | Wall s | CPU s | Peak MiB | First batch ms |
| --- | ---: | ---: | ---: | ---: | ---: |
| stream ×1 | 1.81 / 1.86 / 1.03 | 1.107 / 1.078 / 1.933 | 0.231 / 0.225 / 2.365 | 78 / 78 / 105 | 9.8 / 9.1 / 19.2 |
| stream ×8 | 1.98 / 1.99 / 1.72 | 1.009 / 1.006 / 1.161 | 0.236 / 0.233 / 2.568 | 105 / 106 / 164 | 36.1 / 33.9 / 52.1 |
| stream ×32 | 2.08 / 2.05 / 1.76 | 0.963 / 0.974 / 1.138 | 0.270 / 0.267 / 2.863 | 187 / 187 / 353 | 81.0 / 89.2 / 142.6 |
| table ×1 | 1.81 / 1.84 / 1.09 | 1.103 / 1.086 / 1.841 | 0.252 / 0.247 / 1.950 | 354 / 354 / 770 | 9.6 / 8.6 / 18.5 |
| table ×8 | 1.97 / 1.97 / 1.71 | 1.016 / 1.016 / 1.172 | 0.259 / 0.255 / 2.619 | 356 / 355 / 749 | 37.0 / 40.0 / 47.3 |
| table ×32 | 2.00 / 2.06 / 1.68 | 1.002 / 0.970 / 1.192 | 0.289 / 0.287 / 3.177 | 375 / 374 / 718 | 86.3 / 77.0 / 145.8 |

The in-tree build read at 1.15–1.75× Go's median throughput and finished 60/60
paired scans faster. Standalone read at 1.15–1.79× and finished 60/60 faster.
These results describe this read workload. Other queries, TLS and writes can differ.

[Method and revisions](https://github.com/RyanCallahan312/blood-adbc-mysql/blob/88654f96141cb952181eb5aec96d9200ceae86ed/bench/README.md#comparing-layout-changes) · [Timings](https://github.com/RyanCallahan312/blood-adbc-mysql/blob/88654f96141cb952181eb5aec96d9200ceae86ed/bench/layout-timings.jsonl) · [Allocations](https://github.com/RyanCallahan312/blood-adbc-mysql/blob/88654f96141cb952181eb5aec96d9200ceae86ed/bench/layout-allocations.jsonl)

### Earlier timings and allocation counts after the dev sync

The [in-tree library](https://github.com/RyanCallahan312/blood/tree/635f410d0a83be413c8fff59b95ffe31d75195e0), [standalone library](https://github.com/RyanCallahan312/blood-adbc-mysql/tree/6fc650927887731dded816aee3d1d0e5be738d9d) and
[Go v0.9.0](https://github.com/adbc-drivers/mysql/tree/daa1ac20d1708b24d892051a032671e3d379fb39/go)
read two million synthetic rows from MySQL 8.4.10 over plain TCP. ADBC driver manager 1.13.0
and PyArrow 27.0.0 checked the types, values and nulls of all 13 columns before the trials.
Both Blood builds used exact decimal128. The fixture, host and SQL are the same as below.

**In-tree / standalone / Go** in each cell. Medians of 12 fresh-process trials, rotating
through all six client orders twice. Each scan used 10,000-row batches. Throughput is rows
divided by median wall time. Peak RSS and CPU cover the client process. First batch is the
first worker to return rows, including setup. Each lookup trial used 20 warmups and 200
parameterized lookups; the table reports medians of the per-process percentiles.

| Workload | M rows/s | Wall s | CPU s | Peak MiB | First batch ms | Faster scans / 12 (in-tree, standalone) |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| stream ×1 | 1.94 / 2.02 / 1.07 | 1.032 / 0.991 / 1.872 | 0.297 / 0.299 / 2.264 | 77 / 77 / 105 | 7.4 / 8.0 / 18.5 | 12, 12 |
| stream ×8 | 2.31 / 2.29 / 1.94 | 0.866 / 0.875 / 1.033 | 0.303 / 0.306 / 2.643 | 104 / 104 / 165 | 35.9 / 35.0 / 48.6 | 12, 12 |
| stream ×32 | 2.34 / 2.36 / 1.93 | 0.854 / 0.849 / 1.037 | 0.340 / 0.339 / 2.945 | 190 / 188 / 349 | 82.7 / 88.9 / 142.8 | 12, 12 |
| table ×1 | 1.88 / 1.92 / 1.09 | 1.066 / 1.042 / 1.835 | 0.321 / 0.319 / 1.936 | 354 / 354 / 770 | 7.2 / 7.1 / 18.7 | 12, 12 |
| table ×8 | 2.30 / 2.31 / 1.94 | 0.871 / 0.864 / 1.029 | 0.319 / 0.319 / 2.675 | 356 / 356 / 777 | 34.9 / 36.4 / 46.1 | 12, 12 |
| table ×32 | 2.30 / 2.34 / 1.93 | 0.868 / 0.855 / 1.035 | 0.349 / 0.350 / 3.253 | 371 / 370 / 742 | 104.1 / 95.1 / 133.5 | 12, 12 |

| Single connection | In-tree / standalone / Go |
| --- | ---: |
| First open, ms | 2.57 / 2.45 / 6.93 |
| Lookup p50, µs | 285 / 276 / 644 |
| Lookup p95, µs | 340 / 337 / 728 |
| Lookup p99, µs | 372 / 365 / 797 |
| CPU for 200 lookups, s | 0.015 / 0.015 / 0.204 |
| Peak MiB | 72 / 72 / 91 |
| Library bytes | 1,879,367 / 1,895,895 / 32,719,106 |

Both Blood builds finished all 72 paired scans faster than Go. Median throughput was
1.18–1.81× Go's in-tree and 1.18–1.89× standalone. Go returned the first batch sooner
in 4 pairs against the in-tree driver and 2 against standalone, and won one p99 lookup
comparison against each. These are reads on a shared host and server. They don't predict
results for arbitrary queries, writes or TLS.

**Driver allocations**, same column order, six separate probe trials. Totals include each
runtime's heap counters plus direct C allocations. These are cumulative, not peak memory.
The counters exclude loading the library, the driver manager and Python. Blood counts on
the calling threads; Go counts its entire runtime. Accounting for reuse and rounding differs.
Counts and bytes are rounded to the nearest whole number. Each build made zero direct C
heap requests while opening; the totals there come from runtime counters alone.

| Workload | Allocation count | Cumulative bytes |
| --- | ---: | ---: |
| Open | 35 / 35 / 154 | 16,814 / 16,782 / 21,328 |
| 200 lookups | 17,620 / 17,620 / 147,358 | 5,474,240 / 5,167,040 / 11,826,420 |
| stream ×1 | 9,502 / 9,502 / 67,783,818 | 285,631,486 / 285,527,518 / 2,408,727,888 |
| stream ×8 | 10,223 / 10,223 / 67,788,889 | 295,853,730 / 295,738,786 / 2,409,227,380 |
| stream ×32 | 13,824 / 13,824 / 67,813,397 | 365,325,748 / 365,160,884 / 2,413,722,608 |
| table ×1 | 9,514 / 9,514 / 67,783,947 | 285,692,958 / 285,588,990 / 2,408,753,492 |
| table ×8 | 10,271 / 10,271 / 67,789,129 | 295,915,042 / 295,800,098 / 2,409,272,008 |
| table ×32 | 13,856 / 13,856 / 67,813,733 | 365,358,772 / 365,193,908 / 2,413,782,396 |

Before adjusting the read size, opening the in-tree driver requested 274,894 bytes
versus 21,336 for Go. It now requests 16,814, compared with 21,328 for Go. The original
post-sync timing run, the allocation baseline and both final runs are preserved with their
[builds and reproduction commands](https://github.com/RyanCallahan312/blood-adbc-mysql/blob/65e36eb202080296b2312e4287d5706e37c2c5f5/bench/README.md#measured-revisions).
[Timings](https://github.com/RyanCallahan312/blood-adbc-mysql/blob/65e36eb202080296b2312e4287d5706e37c2c5f5/bench/read-timings.jsonl) · [Allocation observations](https://github.com/RyanCallahan312/blood-adbc-mysql/blob/65e36eb202080296b2312e4287d5706e37c2c5f5/bench/read-allocations.jsonl)

### Earlier standalone benchmark: ADBC Driver Foundry MySQL go/v0.9.0

The standalone driver on Blood 0.0.24 and the [Go driver](https://github.com/adbc-drivers/mysql/tree/daa1ac20d1708b24d892051a032671e3d379fb39/go)
on Go 1.27.5, both loaded by ADBC driver manager 1.13.0 and PyArrow 27.0.0 on an 18-core arm64 Mac.
MySQL 8.4.10 ran in Docker over plain TCP. The benchmark compared all 13 columns on all 2,000,000
synthetic rows before timing. The SQL uses explicit widths for matching Arrow types, including
decimal128(20,6). Fields can differ in nullability declarations and metadata.

Medians of ten alternating trials in fresh client processes. **Blood / Go** in each pair.
Streaming consumes one batch at a time; table mode keeps the results. Both use 10,000-row batches.
CPU and peak RSS cover the client process. First batch includes connection setup and is the first
worker to return rows. Wins count the pairs with lower Blood wall time.

| Mode | Connections | M rows/s | Wall s | CPU s | Peak MiB | First batch ms | Wins / 10 |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| stream | 1 | 1.65 / 0.96 | 1.212 / 2.080 | 0.330 / 2.506 | 78 / 105 | 8.0 / 20.8 | 10 |
| stream | 8 | 2.00 / 1.75 | 1.000 / 1.140 | 0.328 / 2.827 | 113 / 163 | 43.0 / 51.9 | 9 |
| stream | 32 | 2.10 / 1.79 | 0.954 / 1.118 | 0.366 / 3.144 | 204 / 346 | 117.5 / 154.2 | 10 |
| table | 1 | 1.81 / 1.05 | 1.108 / 1.912 | 0.333 / 2.005 | 354 / 787 | 7.9 / 21.0 | 10 |
| table | 8 | 2.14 / 1.88 | 0.934 / 1.063 | 0.327 / 2.684 | 357 / 757 | 36.1 / 48.2 | 10 |
| table | 32 | 2.19 / 1.84 | 0.912 / 1.088 | 0.359 / 3.255 | 376 / 750 | 97.7 / 134.1 | 9 |

On one connection the first open took 2.61 / 7.52 ms. After 20 warmups, 200 parameterized
primary-key lookups per process took 273 / 651 µs at p50, 358 / 863 µs at p95 and 612 / 1,034 µs
at p99. These are medians of the per-process percentiles. Client CPU for the 200 lookups was
0.015 / 0.212 s and peak RSS was 72 / 91 MiB. The libraries were 1,895,879 / 32,719,106 bytes.

Blood finished 58 of the 60 paired scans faster. At higher concurrency both clients share the
server and the host, and some individual runs favored Go. These measurements describe this read
workload on a shared machine. They do not establish how other queries, TLS or other hosts compare.

Reproduce with `bench/run.sh adbc --runs 10 --output results.jsonl` in the
[standalone checkout](https://github.com/RyanCallahan312/blood-adbc-mysql/tree/aed267c2b85e359cc964e9ce9c7a09e560612adb/bench). [Raw trials](https://github.com/RyanCallahan312/blood-adbc-mysql/blob/aed267c2b85e359cc964e9ce9c7a09e560612adb/bench/mysql-8.4.10-arm64.jsonl).

### Before and after, and the in-tree build

A separate six-round comparison rotated the old Blood build, the optimized one and Go.
Median lookup latency fell from **517 to 300 µs** (42%); Go took 648 µs in those rounds.
The server counted one prepare for 20 executions of the same query instead of 21, excluding
the status query.

The in-tree library, built with the development compiler, also ran six rounds against Go.
It won five of the six scan medians. For an eight-connection table it won four pairs but
lost the median, 1.378 s against 1.291 s. We added 24 rounds for that case with the standalone
library as a third client. In the added rounds the in-tree, standalone and Go medians were
0.997, 0.972 and 1.108 s. Keeping all 30 pairs, the in-tree build won 22 and took **1.029 s
against 1.141 s**. The initial reversal illustrates the variability of parallel reads on this host.

[Builds, commands and raw observations](https://github.com/RyanCallahan312/blood-adbc-mysql/blob/65384d1242258ede7b5fb957c2323e4a8ff97de8/bench/README.md#other-measurements).

### Earlier connection and Arrow allocation changes

`blood profile mysql_adbc.example.main --alloc` on a single plain TCP `SELECT 1` traced a
256 KiB allocation to the receive buffer. The socket reserves the whole request even if the
read would block. Read the greeting and control replies in 4 KiB chunks, then request 256 KiB
when a result needs more data while streaming. These are read sizes, not packet limits. TLS
still reads through its stream. At this stage compressed frames kept the larger read size. The same
profile fell from 262.9 KiB to 10.9 KiB allocated. The four pointers returned by `dladdr`
now live on the stack.

A 13-column batch exported to C used to repeat the same lender handle, slot and zero buffer
in 14 blocks. The first change kept one header and saved all block addresses with the batch
until the last release. This saved 424 bytes per such batch, including unused end padding.
A consumer that moves out one column keeps its siblings' small C descriptors alive too;
the Arrow buffers already stayed alive together. An independently owned parent must call
each child's release callback: a moved child can still belong to a loan.

### Reusing a prepared statement

A typical ADBC client prepares a statement for its schema before binding it. The driver used to
close it, then prepare the same SQL on every execute. On 20 indexed lookups the server counted 23
prepares, including the status query. Now it counts two: the lookup and the status query.

Keep at most one prepared statement per session after a tagged `describe`. Reuse it only for the
same tag and SQL, and send the types and values on each execution. A change in parameter types
requires a fresh prepare: after an integer, MySQL can read `"012"` as 12. Keep the type codes, not
the values. Read result columns from each execution so a schema change is visible. Other commands
(including `USE`) and execution errors discard the statement. A session ending with one still open
releases it on disconnect.

### Sizing batches and decoding decimals

Wait for a row before allocating a batch. If the next packet already shows the end marker,
allocate for just that row. The marker is a size hint only: the usual sequence, length, status
and cancellation checks still decide whether the result succeeded. A full batch followed by the
end needs no spare batch.

For exact decimals the whole digits after leading zeroes, plus the scale, bound the magnitude.
Up to 19 digits fit in an unsigned word. Only wider values need the high word during digit
accumulation; padding and negation still use both. On the same two million rows, `blood profile`
measured 4.36 billion instructions before this change and 3.96 billion after it.

### Earlier comparisons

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
