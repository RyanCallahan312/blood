# parquet

Reads and writes Apache Parquet files in pure Blood: every type, encoding, codec and page version in the
format, nested data, indexes, encryption and Arrow conversion. [CONFORMANCE.md](CONFORMANCE.md) lists each
feature of the format with the tests that cover it.

**Status:** early (alpha) · zero `unsafe` · zero FFI

| Package | What it does | Capabilities |
|---|---|---|
| `parquet` | Reading and writing, over bytes or a function that fetches byte ranges | `.Scheduler` |
| `parquet.io` | Files on disk, read by position and written one row group at a time | `.Fs`, `.Scheduler` |
| `parquet.arrow` | Conversion to and from `arrow` record batches | `.Scheduler` |

The encryption is built on Blood's cryptography, which **hasn't been audited**. Don't rely on it to protect
real data.

## Usage

Write a file:

```blood
/// Store prices with a dictionary for the region, a bloom filter and Zstandard compression.
fn write_prices(path: str, regions: [str], prices: Vec<f64>) needs { std.sys.Fs } fails { std.sys.IoError, parquet.Error } {
    let schema: Vec<parquet.SchemaElement> = [
        parquet.SchemaElement.group("schema", .Required, 2),
        parquet.SchemaElement.column("region", .Required, .ByteArray).with_logical(.String),
        parquet.SchemaElement.column("price", .Required, .Double),
    ]
    let options = parquet.WriteOptions { column: parquet.ColumnOptions { codec: .Zstd, bloom_filter_fpp: .Some(0.01) } }
    let _ = parquet.io.write_file(path, move schema, move options) { mut w =>
        let names = parquet.Values.new(.ByteArray, 0)
        for r in regions {
            names.bytes.push_bytes(r)
            names.offsets.push(names.bytes.len())
        }
        let numbers = parquet.Values.new(.Double, 0)
        numbers.f64s = prices.clone()
        // Call this as often as you like. Finished row groups go to disk right away.
        w.write_batch([
            parquet.Column { values: move names, num_rows: regions.len },
            parquet.Column { values: move numbers, num_rows: prices.len() },
        ])?
    }?
}
```

Read part of it back:

```blood
/// Prices of one region. Statistics, page indexes and bloom filters keep most of the file unread.
fn prices_in(path: str, name: str) -> Vec<f64> needs { std.sys.Fs } fails { std.sys.IoError, parquet.Error } {
    let file = parquet.io.FileReader.open(path, parquet.ReadOptions {})?
    defer parquet.io.FileReader.close(move file)
    let found: Vec<f64> = []
    for rg in 0..file.metadata().row_groups.len() {
        let wanted: Vec<parquet.Condition> = [.Compare { column: 0, op: .Eq, value: std.bytes.of_str(name) }]
        let rows = file.find_rows(rg, wanted)?
        if rows.is_empty() { continue }
        found.append_copy(file.read_column(rg, 1, .Some(move rows))?.values.f64s)
    }
    found
}
```

### Reading

| To get | Call |
|---|---|
| The footer | `read_metadata`, or `read_encrypted_metadata` with keys |
| A column's values and levels | `read_column` |
| The same with values in Arrow's layout, for your own conversion | `read_arrow_column` |
| A column's distinct values, and a code for each value | `read_column_codes` |
| Structs, lists and maps, for some or all fields | `read_table` |
| Some rows at a time | `BatchReader`, or `parquet.io.FileReader.batches` |
| Rows that match conditions | `find_rows`, or `plan_rows` to use only indexes and statistics |
| Variants and file references | `read_variants` and `read_files`, on an array from `read_table` |
| Arrow data | `parquet.arrow.read_batch` |

These take the file as bytes. Those that start with `fetch_`, along with `find_rows`, `plan_rows` and
`BatchReader`, instead take a function that returns the bytes in a range, so data can come from anywhere.
`parquet.io.FileReader` does this for files on disk, and also follows chunks that a `_metadata` file places in
other files.

A `Column` stores only present values. `validity()` marks which slots are present; `padded_values()` fills
the missing slots with zero, false or empty bytes. A slot is a row unless the column is repeated. For a list
or map, use the repetition levels to find row boundaries, or use `read_table` for assembled rows.

`read_column_codes` returns a dictionary for one column of one row group and an `INT32` code for each
present value. Use `result.codes.validity()` and `result.codes.padded_values().i32s` for aligned slots.
Check validity first: code zero also refers to the first dictionary entry. Codes are local to the result;
compare dictionary values before combining codes from different row groups. Duplicate entries are merged
and values from non-dictionary pages get codes too.

This helps most when a file uses a dictionary. In 4 million rows, reading 50 region names as codes and
counting each took 60% as long as reading the strings. Nearly unique names took 121 ms instead of 6.

An annotation such as `DECIMAL` or `TIMESTAMP` is reported on the leaf but doesn't change the values, which stay in their
physical type. `parquet.arrow` does convert them.

### Writing

`FileWriter` takes leaf columns (`write_batch`, `write_row_group`), nested arrays (`write_table`) or variants
(`write_variants`). Build a schema from `SchemaElement` with `schema_struct`, `schema_list`, `schema_map`,
`schema_variant`, `schema_file` and `schema_vector`. `WriteOptions` sets the codec, encoding, dictionary, page
version, page and row group sizes, statistics, indexes, bloom filters, sorting columns, metadata and
encryption, for the whole file or for single columns.

By default the writer produces V1 pages with Snappy, dictionaries where they help, checksums, statistics and
page indexes. It drops a dictionary when nearly all values are distinct.

### Using every core

These do the same work on every thread that `std.tasks.Tasks` offers:

| Instead of | Call |
|---|---|
| `read_column` for each chunk | `read_columns` with a list of `ChunkRef` |
| `read_arrow_column` for each chunk | `read_arrow_columns` with a list of `ChunkRef` |
| `read_table` for each row group | `read_tables` |
| `write_row_group` for each group | `FileWriter.write_row_groups` |
| `parquet.arrow.read_batch` for each row group | `parquet.arrow.read_batches` |
| `parquet.arrow.write_batch` and `flush` for each batch | `parquet.arrow.write_batches` |
| `write_row_group`, for columns your own tasks make | `FileWriter.encoder`, `FieldEncoder.encode` in each task, then `FileWriter.append_fields` |

```blood
/// Rewrite a file with Zstandard, using every core.
fn recompress(file: [u8]) -> Vec<u8> needs { std.tasks.Tasks } fails { parquet.Error } {
    let meta = parquet.read_metadata(file, parquet.Limits.default())?
    let groups: Vec<u64> = [g for g in 0..meta.row_groups.len()]
    let batches = parquet.arrow.read_batches(file, meta, groups, [], parquet.ReadOptions {}, parquet.arrow.ConvertOptions {})?
    if batches.is_empty() { fail .InvalidArgument { msg: "no rows" } }
    let options = parquet.WriteOptions { column: parquet.ColumnOptions { codec: .Zstd } }
    let w = parquet.arrow.new_writer(batches[0].schema(), move options)?
    parquet.arrow.write_batches(mut w, batches)?
    let (out, _) = parquet.FileWriter.finish(move w)?
    out
}
```

Your program chooses the threads with `provide { std.tasks.Tasks = std.tasks.PoolTasks }`. If its package lists `caps`, include
`.Scheduler`, and grant it to these packages: `Dep { name: "parquet", caps: [.Scheduler] }`. Results come back in the order you asked for, and files hold the same bytes as when written on one thread. Everything a call reads or
writes is in memory at once, so pass a few row groups at a time for a large file. Encrypted files are written on one thread, because their
nonces come from a counter. `parquet.io` has `read_columns`, `read_tables` and `write_row_groups` for files on disk.

### Query functions

These scan `BOOLEAN`, `INT32`, `INT64`, `DOUBLE` and `BYTE_ARRAY` columns without building whole columns.
Use a dotted path such as `address.city` for a leaf inside a struct. A leaf must have no repeated fields and
at most one optional field along its path (`max_rep == 0`, `max_def <= 1`).

In this example, both `region` and `price` are integer columns.

```blood
fn sum_price_for_region(file: [u8], region_id: i64) -> parquet.FilterSumResult fails { parquet.Error } {
    let meta = parquet.read_metadata_slice(file)?
    let region_col = parquet.find_column(meta, "region")?
    let price_col = parquet.find_column(meta, "price")?
    let preds: Vec<parquet.Predicate> = [parquet.Predicate { col_index: region_col, op: .Eq, value: .Int { v: region_id } }]
    let sums: Vec<u64> = [price_col]
    parquet.filter_sum_slice(file, meta, preds, sums)?
}
```

- `sum_column_slice`: exact 128-bit sum and null count of an integer column.
- `stats_column_slice`: count, nulls, minimum and maximum of a column.
- `filter_sum_slice`: sums over the rows that match every predicate.
- `row_group_can_match` and `stats_can_match`: whether statistics rule a predicate out.

Unsigned columns use their full unsigned value, while integer literals in predicates are signed 64-bit. A
file may have nested columns beside the ones you query. These functions read every encoding and codec, and are
fastest with `PLAIN`, dictionary and `DELTA_BINARY_PACKED` values. They have fixed size limits, and refuse
encrypted files and chunks stored in other files. Use `read_column` for anything else.

## Limits and refusals

- `Limits` bounds what a file can make the reader allocate: 64 MiB for a page, 64 Mi rows in a row group and
  4 GiB for a decoded column by default. Raise a field for a larger file, or use `Limits.format_maximum()`
  for files you trust.
- A page whose checksum is wrong is an error, unless `verify_crc` is off.
- The writer refuses values that contradict the schema, and annotations and encodings that a column's type can't
  carry. A row group that fails to write leaves nothing in the file, and you can go on with the next one.
- An encrypted file holds at most 32,768 row groups, and at most 32,768 pages in each column chunk.
- Every encrypted file needs a new random `seed` in `EncryptionOptions`. Reusing one with the same key exposes
  both files.
- `parquet.arrow` refuses values that Parquet can't store exactly, and timestamps that don't fit their Arrow
  type. `pkg/arrow` has no union, run-end encoded or view arrays.
- PyArrow and DuckDB don't support everything the format allows.
  [CONFORMANCE.md](CONFORMANCE.md#checks-against-other-readers) says what they can't read.

## Speed

Milliseconds to read and write 4 million rows of nine columns on an Apple M5 Pro, beside PyArrow 27.0.0
with the same row groups, page limits and codec. On one thread, each number adds up the fastest run for each column. On all 18 cores, the
whole table goes to or from Arrow. PyArrow only writes on one thread.

| Codec | One thread: read | PyArrow | Write | PyArrow | All cores: read | PyArrow | Write | PyArrow |
|---|---|---|---|---|---|---|---|---|
| none | 17 | 62 | 38 | 368 | 4.8 | 13 | 12 | 376 |
| Snappy | 77 | 116 | 165 | 494 | 8.6 | 23 | 19 | 508 |
| Zstandard | 92 | 147 | 313 | 566 | 9.5 | 27 | 34 | 567 |

Totals hide differences between columns. Plain numbers without compression read about as fast as in PyArrow,
and Zstandard writes of long unique strings take 12% longer. `bparquet --time` in
`apps/bparquet` measures a file of your own.

## Source layout

| Path | Contents |
|---|---|
| `meta.blood`, `meta/`, `thrift.blood`, `thrift/` | Footer and page headers, and their Thrift encoding |
| `encoding.blood`, `encoding/` | Value and level encodings |
| `codec.blood` | Page compression |
| `reader.blood`, `reader/` | Column reads, pruning, batches and the query functions |
| `writer/` | Pages, dictionaries, statistics, indexes and files |
| `nested/` | Structs, lists and maps, to and from levels |
| `order.blood`, `bloom.blood`, `geo.blood` | Value order, bloom filters and geospatial statistics |
| `crypto/`, `variant/`, `special_groups.blood` | Encryption, variants, file references and finite vectors |
