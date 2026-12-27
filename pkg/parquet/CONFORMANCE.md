# Parquet conformance

Status: normative. What `pkg/parquet` supports, with one row for each feature of the format.

| Source | Pin |
|---|---|
| [parquet-format](https://github.com/apache/parquet-format) (`parquet.thrift` and the spec documents) | `c71c5eff3c6c9a1ce9352b83693bc589cf299b74` (2026-12-14) |
| [parquet-testing](https://github.com/apache/parquet-testing) | `dd09f3582a7aa86ad6cc6d8445972c845b7b9698` (2026-12-14) |
| [Implementation status](https://parquet.apache.org/docs/file-format/implementationstatus/) | page revision `ef2bde53` (2026-12-01) |

`yes` is supported and tested. `n/a` has no meaning in that direction; [the notes](#rows-marked-na) say
why. **Test** links the tests that prove the row, and a test in `fixture_tests.blood` fails when a link
names one that doesn't exist.

Read: 192 yes, 3 n/a. Write: 175 yes, 20 n/a.

## Physical types (`Type`)

| Feature | Read | Write | Test |
|---|---|---|---|
| `BOOLEAN = 0` | yes | yes | [every type, encoding and codec round-trips in V1 pages](writer/writer_tests.blood)<br>[every type, encoding and codec round-trips in V2 pages](writer/writer_tests.blood)<br>[every parquet-testing file decodes to the recorded values](fixture_tests.blood) |
| `INT32 = 1` | yes | yes | [every type, encoding and codec round-trips in V1 pages](writer/writer_tests.blood)<br>[every type, encoding and codec round-trips in V2 pages](writer/writer_tests.blood)<br>[every parquet-testing file decodes to the recorded values](fixture_tests.blood) |
| `INT64 = 2` | yes | yes | [every type, encoding and codec round-trips in V1 pages](writer/writer_tests.blood)<br>[every type, encoding and codec round-trips in V2 pages](writer/writer_tests.blood)<br>[every parquet-testing file decodes to the recorded values](fixture_tests.blood) |
| `INT96 = 3` (deprecated) | yes | yes | [every type, encoding and codec round-trips in V1 pages](writer/writer_tests.blood)<br>[every type, encoding and codec round-trips in V2 pages](writer/writer_tests.blood)<br>[every parquet-testing file decodes to the recorded values](fixture_tests.blood) |
| `FLOAT = 4` | yes | yes | [every type, encoding and codec round-trips in V1 pages](writer/writer_tests.blood)<br>[every type, encoding and codec round-trips in V2 pages](writer/writer_tests.blood)<br>[every parquet-testing file decodes to the recorded values](fixture_tests.blood) |
| `DOUBLE = 5` | yes | yes | [every type, encoding and codec round-trips in V1 pages](writer/writer_tests.blood)<br>[every type, encoding and codec round-trips in V2 pages](writer/writer_tests.blood)<br>[every parquet-testing file decodes to the recorded values](fixture_tests.blood) |
| `BYTE_ARRAY = 6` | yes | yes | [every type, encoding and codec round-trips in V1 pages](writer/writer_tests.blood)<br>[every type, encoding and codec round-trips in V2 pages](writer/writer_tests.blood)<br>[every parquet-testing file decodes to the recorded values](fixture_tests.blood) |
| `FIXED_LEN_BYTE_ARRAY = 7` | yes | yes | [every type, encoding and codec round-trips in V1 pages](writer/writer_tests.blood)<br>[every type, encoding and codec round-trips in V2 pages](writer/writer_tests.blood)<br>[every parquet-testing file decodes to the recorded values](fixture_tests.blood) |

## Legacy converted types (`ConvertedType`)

Read: mapped to a logical type when `logicalType` is absent. Write: emitted beside the logical type.

| Feature | Read | Write | Test |
|---|---|---|---|
| `UTF8 = 0` | yes | yes | [every logical type is written with its converted type and values](writer/annotations_tests.blood) |
| `MAP = 1` | yes | yes | [standard lists and maps keep their nullability](nested/tree_tests.blood)<br>[a nullable list of structs with maps round-trips through a file](nested/shred_tests.blood) |
| `MAP_KEY_VALUE = 2` | yes | yes | [a schema keeps the deprecated MAP_KEY_VALUE annotation](writer/annotations_tests.blood)<br>[nested columns assemble into the recorded rows](fixture_tests.blood) |
| `LIST = 3` | yes | yes | [standard lists and maps keep their nullability](nested/tree_tests.blood)<br>[a nullable list of structs with maps round-trips through a file](nested/shred_tests.blood) |
| `ENUM = 4` | yes | yes | [every logical type is written with its converted type and values](writer/annotations_tests.blood) |
| `DECIMAL = 5` | yes | yes | [every logical type is written with its converted type and values](writer/annotations_tests.blood) |
| `DATE = 6` | yes | yes | [every logical type is written with its converted type and values](writer/annotations_tests.blood) |
| `TIME_MILLIS = 7` | yes | yes | [every logical type is written with its converted type and values](writer/annotations_tests.blood) |
| `TIME_MICROS = 8` | yes | yes | [every logical type is written with its converted type and values](writer/annotations_tests.blood) |
| `TIMESTAMP_MILLIS = 9` | yes | yes | [every logical type is written with its converted type and values](writer/annotations_tests.blood) |
| `TIMESTAMP_MICROS = 10` | yes | yes | [every logical type is written with its converted type and values](writer/annotations_tests.blood) |
| `UINT_8 = 11` | yes | yes | [every logical type is written with its converted type and values](writer/annotations_tests.blood) |
| `UINT_16 = 12` | yes | yes | [every logical type is written with its converted type and values](writer/annotations_tests.blood) |
| `UINT_32 = 13` | yes | yes | [every logical type is written with its converted type and values](writer/annotations_tests.blood) |
| `UINT_64 = 14` | yes | yes | [every logical type is written with its converted type and values](writer/annotations_tests.blood) |
| `INT_8 = 15` | yes | yes | [every logical type is written with its converted type and values](writer/annotations_tests.blood) |
| `INT_16 = 16` | yes | yes | [every logical type is written with its converted type and values](writer/annotations_tests.blood) |
| `INT_32 = 17` | yes | yes | [every logical type is written with its converted type and values](writer/annotations_tests.blood) |
| `INT_64 = 18` | yes | yes | [every logical type is written with its converted type and values](writer/annotations_tests.blood) |
| `JSON = 19` | yes | yes | [every logical type is written with its converted type and values](writer/annotations_tests.blood) |
| `BSON = 20` | yes | yes | [every logical type is written with its converted type and values](writer/annotations_tests.blood) |
| `INTERVAL = 21` | yes | yes | [every logical type is written with its converted type and values](writer/annotations_tests.blood) |

## Logical types (`LogicalType`)

| Feature | Read | Write | Test |
|---|---|---|---|
| 1 `STRING` | yes | yes | [every logical type is written with its converted type and values](writer/annotations_tests.blood) |
| 2 `MAP` | yes | yes | [a nullable list of structs with maps round-trips through a file](nested/shred_tests.blood)<br>[nested columns assemble into the recorded rows](fixture_tests.blood) |
| 3 `LIST` | yes | yes | [a nullable list of structs with maps round-trips through a file](nested/shred_tests.blood)<br>[nested columns assemble into the recorded rows](fixture_tests.blood) |
| 4 `ENUM` | yes | yes | [every logical type is written with its converted type and values](writer/annotations_tests.blood) |
| 5 `DECIMAL` on `INT32` | yes | yes | [every logical type is written with its converted type and values](writer/annotations_tests.blood) |
| 5 `DECIMAL` on `INT64` | yes | yes | [every logical type is written with its converted type and values](writer/annotations_tests.blood) |
| 5 `DECIMAL` on `BYTE_ARRAY` | yes | yes | [every logical type is written with its converted type and values](writer/annotations_tests.blood) |
| 5 `DECIMAL` on `FIXED_LEN_BYTE_ARRAY` | yes | yes | [every logical type is written with its converted type and values](writer/annotations_tests.blood) |
| 6 `DATE` | yes | yes | [every logical type is written with its converted type and values](writer/annotations_tests.blood) |
| 7 `TIME` `MILLIS` (UTC and local) | yes | yes | [every logical type is written with its converted type and values](writer/annotations_tests.blood) |
| 7 `TIME` `MICROS` (UTC and local) | yes | yes | [every logical type is written with its converted type and values](writer/annotations_tests.blood) |
| 7 `TIME` `NANOS` (UTC and local) | yes | yes | [every logical type is written with its converted type and values](writer/annotations_tests.blood) |
| 8 `TIMESTAMP` `MILLIS` (UTC and local) | yes | yes | [every logical type is written with its converted type and values](writer/annotations_tests.blood) |
| 8 `TIMESTAMP` `MICROS` (UTC and local) | yes | yes | [every logical type is written with its converted type and values](writer/annotations_tests.blood) |
| 8 `TIMESTAMP` `NANOS` (UTC and local) | yes | yes | [every logical type is written with its converted type and values](writer/annotations_tests.blood) |
| 8 `TIMESTAMP` on `FIXED_LEN_BYTE_ARRAY(12)` | yes | yes | [every logical type is written with its converted type and values](writer/annotations_tests.blood)<br>[96-bit timestamps have the documented values](arrow/arrow_tests.blood) |
| 10 `INTEGER` 8/16/32/64, signed and unsigned | yes | yes | [every logical type is written with its converted type and values](writer/annotations_tests.blood)<br>[pruning keeps every matching row for each type and order](reader/fetch_tests.blood) |
| 11 `UNKNOWN` (always null) | yes | yes | [every logical type is written with its converted type and values](writer/annotations_tests.blood)<br>[every parquet-testing file decodes to the recorded values](fixture_tests.blood) |
| 12 `JSON` | yes | yes | [every logical type is written with its converted type and values](writer/annotations_tests.blood) |
| 13 `BSON` | yes | yes | [every logical type is written with its converted type and values](writer/annotations_tests.blood) |
| 14 `UUID` | yes | yes | [every logical type is written with its converted type and values](writer/annotations_tests.blood) |
| 15 `FLOAT16` | yes | yes | [every logical type is written with its converted type and values](writer/annotations_tests.blood) |
| 16 `VARIANT`, unshredded | yes | yes | [official values decode as documented](variant/variant_tests.blood)<br>[variants round-trip through every shredded schema](variant/variant_tests.blood) |
| 16 `VARIANT`, shredded | yes | yes | [shredded variants from parquet-testing come back whole](variant/variant_tests.blood)<br>[variants round-trip through every shredded schema](variant/variant_tests.blood) |
| 17 `GEOMETRY` (`crs`) | yes | yes | [every logical type is written with its converted type and values](writer/annotations_tests.blood)<br>[written files carry geospatial statistics that prune row groups](geo_tests.blood) |
| 18 `GEOGRAPHY` (`crs`, all five `EdgeInterpolationAlgorithm` values) | yes | yes | [every logical type is written with its converted type and values](writer/annotations_tests.blood)<br>[every parquet-testing file decodes to the recorded values](fixture_tests.blood) |
| 19 `FILE` | yes | yes | [file references resolve and check as documented](special_groups_tests.blood)<br>[nested columns assemble into the recorded rows](fixture_tests.blood) |
| 20 `FINITE_VECTOR` | yes | yes | [finite vectors have to be whole and finite](special_groups_tests.blood)<br>[nested columns assemble into the recorded rows](fixture_tests.blood) |
| `INTERVAL` (converted type only; logical id 9 is reserved) | yes | yes | [every logical type is written with its converted type and values](writer/annotations_tests.blood) |
| Unrecognized logical type or type combination: annotation and column order ignored | yes | n/a | [an annotation the reader doesn't know is ignored with its statistics](writer/annotations_tests.blood) |

## Schemas and nesting

| Feature | Read | Write | Test |
|---|---|---|---|
| `REQUIRED = 0` | yes | yes | [every type, encoding and codec round-trips in V1 pages](writer/writer_tests.blood)<br>[every type, encoding and codec round-trips in V2 pages](writer/writer_tests.blood) |
| `OPTIONAL = 1` | yes | yes | [every type, encoding and codec round-trips in V1 pages](writer/writer_tests.blood)<br>[every type, encoding and codec round-trips in V2 pages](writer/writer_tests.blood) |
| `REPEATED = 2` | yes | yes | [a nullable list of structs with maps round-trips through a file](nested/shred_tests.blood)<br>[a repeated field without an annotation is a required list](nested/tree_tests.blood) |
| Repetition and definition levels at any depth | yes | yes | [shredding undoes assembly in every nested test file](nested/shred_tests.blood)<br>[nested columns assemble into the recorded rows](fixture_tests.blood) |
| Structs (plain groups) | yes | yes | [a required field of a null struct lines up with its struct](nested/shred_tests.blood)<br>[nested columns assemble into the recorded rows](fixture_tests.blood) |
| Three-level lists | yes | yes | [a nullable list of structs with maps round-trips through a file](nested/shred_tests.blood)<br>[nested columns assemble into the recorded rows](fixture_tests.blood) |
| Maps | yes | yes | [a nullable list of structs with maps round-trips through a file](nested/shred_tests.blood)<br>[nested columns assemble into the recorded rows](fixture_tests.blood) |
| Legacy list rules 1 to 5 | yes | n/a | [older list layouts follow the format's rules](nested/tree_tests.blood)<br>[nested columns assemble into the recorded rows](fixture_tests.blood) |
| Legacy maps: `MAP_KEY_VALUE`, misnamed fields, key-only maps | yes | n/a | [nested columns assemble into the recorded rows](fixture_tests.blood) |
| Unannotated repeated fields read as required lists | yes | n/a | [a repeated field without an annotation is a required list](nested/tree_tests.blood)<br>[nested columns assemble into the recorded rows](fixture_tests.blood) |
| `SchemaElement.type_length` | yes | yes | [every logical type is written with its converted type and values](writer/annotations_tests.blood)<br>[every type, encoding and codec round-trips in V1 pages](writer/writer_tests.blood) |
| `SchemaElement.scale` and `precision` | yes | yes | [every logical type is written with its converted type and values](writer/annotations_tests.blood) |
| `SchemaElement.field_id` | yes | yes | [every logical type is written with its converted type and values](writer/annotations_tests.blood) |
| `SchemaElement.logicalType` | yes | yes | [every logical type is written with its converted type and values](writer/annotations_tests.blood) |

## Encodings (`Encoding`)

`GROUP_VAR_INT = 1` was never used and is commented out of the spec, so it has no row.

| Feature | Read | Write | Test |
|---|---|---|---|
| `PLAIN = 0`, every physical type | yes | yes | [every type, encoding and codec round-trips in V1 pages](writer/writer_tests.blood)<br>[every type, encoding and codec round-trips in V2 pages](writer/writer_tests.blood)<br>[every parquet-testing file decodes to the recorded values](fixture_tests.blood) |
| `PLAIN_DICTIONARY = 2` | yes | yes | [deprecated level and dictionary encodings are written on request](writer/annotations_tests.blood)<br>[every parquet-testing file decodes to the recorded values](fixture_tests.blood) |
| `RLE = 3`, levels | yes | yes | [RLE hybrid streams round-trip at every width](encoding/encode_tests.blood)<br>[levels decode from both encodings and reject values above the maximum](encoding/plain_tests.blood)<br>[every type, encoding and codec round-trips in V1 pages](writer/writer_tests.blood) |
| `RLE = 3`, booleans | yes | yes | [RLE booleans carry a length prefix](encoding/split_tests.blood)<br>[every type, encoding and codec round-trips in V1 pages](writer/writer_tests.blood)<br>[every type, encoding and codec round-trips in V2 pages](writer/writer_tests.blood) |
| `BIT_PACKED = 4`, levels (deprecated) | yes | yes | [deprecated level and dictionary encodings are written on request](writer/annotations_tests.blood)<br>[bit-packed levels match the example from the format](encoding/encode_tests.blood)<br>[levels decode from both encodings and reject values above the maximum](encoding/plain_tests.blood) |
| `DELTA_BINARY_PACKED = 5` | yes | yes | [delta integers round-trip at the extremes](encoding/encode_tests.blood)<br>[DuckDB 2.0.1 33-bit INT32 and UINT32 delta pages decode cleanly](integer_tests.blood)<br>[INT32 reads 33-bit deltas, as DuckDB writes them](encoding/encode_tests.blood)<br>[every type, encoding and codec round-trips in V1 pages](writer/writer_tests.blood)<br>[every parquet-testing file decodes to the recorded values](fixture_tests.blood) |
| `DELTA_LENGTH_BYTE_ARRAY = 6` | yes | yes | [DELTA_LENGTH_BYTE_ARRAY decodes the example from the format](encoding/split_tests.blood)<br>[byte array encodings round-trip](encoding/encode_tests.blood)<br>[every type, encoding and codec round-trips in V1 pages](writer/writer_tests.blood) |
| `DELTA_BYTE_ARRAY = 7`, `BYTE_ARRAY` and `FIXED_LEN_BYTE_ARRAY` | yes | yes | [DELTA_BYTE_ARRAY decodes the example from the format](encoding/split_tests.blood)<br>[byte array encodings round-trip](encoding/encode_tests.blood)<br>[every type, encoding and codec round-trips in V1 pages](writer/writer_tests.blood) |
| `RLE_DICTIONARY = 8`, every physical type | yes | yes | [every type, encoding and codec round-trips in V1 pages](writer/writer_tests.blood)<br>[every type, encoding and codec round-trips in V2 pages](writer/writer_tests.blood)<br>[every parquet-testing file decodes to the recorded values](fixture_tests.blood) |
| `BYTE_STREAM_SPLIT = 9`, `FLOAT` and `DOUBLE` | yes | yes | [BYTE_STREAM_SPLIT decodes the example from the format](encoding/split_tests.blood)<br>[every type, encoding and codec round-trips in V1 pages](writer/writer_tests.blood)<br>[every parquet-testing file decodes to the recorded values](fixture_tests.blood) |
| `BYTE_STREAM_SPLIT = 9`, `INT32`, `INT64`, `FIXED_LEN_BYTE_ARRAY` | yes | yes | [every type, encoding and codec round-trips in V1 pages](writer/writer_tests.blood)<br>[every type, encoding and codec round-trips in V2 pages](writer/writer_tests.blood)<br>[every parquet-testing file decodes to the recorded values](fixture_tests.blood) |
| `ALP = 10`, `FLOAT` and `DOUBLE` | yes | yes | [ALP decodes the worked example and keeps the exception's bits](encoding/split_tests.blood)<br>[ALP round-trips decimals, NaN payloads, zeros and infinities bit for bit](encoding/alp_encode_tests.blood)<br>[every type, encoding and codec round-trips in V1 pages](writer/writer_tests.blood) |
| Dictionary fallback within a column chunk | yes | yes | [a dictionary falls back once it's too large](writer/writer_tests.blood) |

## Compression codecs (`CompressionCodec`)

| Feature | Read | Write | Test |
|---|---|---|---|
| `UNCOMPRESSED = 0` | yes | yes | [every type, encoding and codec round-trips in V1 pages](writer/writer_tests.blood)<br>[every type, encoding and codec round-trips in V2 pages](writer/writer_tests.blood)<br>[every parquet-testing file decodes to the recorded values](fixture_tests.blood) |
| `SNAPPY = 1` | yes | yes | [every type, encoding and codec round-trips in V1 pages](writer/writer_tests.blood)<br>[every type, encoding and codec round-trips in V2 pages](writer/writer_tests.blood)<br>[every parquet-testing file decodes to the recorded values](fixture_tests.blood) |
| `GZIP = 2`, including multi-member pages | yes | yes | [every type, encoding and codec round-trips in V1 pages](writer/writer_tests.blood)<br>[every type, encoding and codec round-trips in V2 pages](writer/writer_tests.blood)<br>[every parquet-testing file decodes to the recorded values](fixture_tests.blood) |
| `LZO = 3` | yes | yes | [LZO pages hold liblzo2 blocks in Hadoop framing](writer/writer_tests.blood)<br>[every type, encoding and codec round-trips in V1 pages](writer/writer_tests.blood)<br>[every type, encoding and codec round-trips in V2 pages](writer/writer_tests.blood) |
| `BROTLI = 4` | yes | yes | [every type, encoding and codec round-trips in V1 pages](writer/writer_tests.blood)<br>[every type, encoding and codec round-trips in V2 pages](writer/writer_tests.blood)<br>[every parquet-testing file decodes to the recorded values](fixture_tests.blood) |
| `LZ4 = 5` (deprecated): Hadoop, frame and raw framing | yes | yes | [the deprecated LZ4 codec reads all three framings](codec_tests.blood)<br>[every type, encoding and codec round-trips in V1 pages](writer/writer_tests.blood)<br>[every parquet-testing file decodes to the recorded values](fixture_tests.blood) |
| `ZSTD = 6` | yes | yes | [every type, encoding and codec round-trips in V1 pages](writer/writer_tests.blood)<br>[every type, encoding and codec round-trips in V2 pages](writer/writer_tests.blood)<br>[every parquet-testing file decodes to the recorded values](fixture_tests.blood) |
| `LZ4_RAW = 7` | yes | yes | [every type, encoding and codec round-trips in V1 pages](writer/writer_tests.blood)<br>[every type, encoding and codec round-trips in V2 pages](writer/writer_tests.blood)<br>[every parquet-testing file decodes to the recorded values](fixture_tests.blood) |

## Pages (`PageType`, `PageHeader`)

| Feature | Read | Write | Test |
|---|---|---|---|
| `DATA_PAGE = 0`, `DataPageHeader` | yes | yes | [every type, encoding and codec round-trips in V1 pages](writer/writer_tests.blood)<br>[page headers list every page with its statistics](reader/inspect_tests.blood) |
| `INDEX_PAGE = 1`, `IndexPageHeader`: the spec leaves the body undefined; readers skip it | yes | n/a | [V1 pages may start inside a row, and index pages are skipped](reader/column_tests.blood) |
| `DICTIONARY_PAGE = 2`, `DictionaryPageHeader` | yes | yes | [every type, encoding and codec round-trips in V1 pages](writer/writer_tests.blood)<br>[page headers list every page with its statistics](reader/inspect_tests.blood) |
| `DictionaryPageHeader.is_sorted` | yes | yes | [a dictionary in ascending order says so](writer/writer_tests.blood) |
| `DATA_PAGE_V2 = 3`, `DataPageHeaderV2` | yes | yes | [every type, encoding and codec round-trips in V2 pages](writer/writer_tests.blood)<br>[page headers list every page with its statistics](reader/inspect_tests.blood) |
| `DataPageHeaderV2.is_compressed = false` | yes | yes | [every type, encoding and codec round-trips in V2 pages](writer/writer_tests.blood)<br>[every parquet-testing file decodes to the recorded values](fixture_tests.blood) |
| `PageHeader.crc` | yes | yes | [a corrupt page is read only when its CRC isn't checked](fixture_tests.blood)<br>[every type, encoding and codec round-trips in V1 pages](writer/writer_tests.blood) |
| Page-header `statistics` (V1 and V2) | yes | yes | [page headers list every page with its statistics](reader/inspect_tests.blood)<br>[official pages carry legacy statistics](reader/inspect_tests.blood) |
| V1 pages that start inside a row | yes | n/a | [V1 pages may start inside a row, and index pages are skipped](reader/column_tests.blood) |

## Statistics

| Feature | Read | Write | Test |
|---|---|---|---|
| `Statistics.min` / `max` (deprecated) | yes | yes | [long bounds are cut and marked, and signed integers keep the older fields](writer/annotations_tests.blood)<br>[official pages carry legacy statistics](reader/inspect_tests.blood) |
| `Statistics.min_value` / `max_value` | yes | yes | [long bounds are cut and marked, and signed integers keep the older fields](writer/annotations_tests.blood)<br>[pruning keeps every matching row for each type and order](reader/fetch_tests.blood) |
| `Statistics.null_count` | yes | yes | [statistics count NaNs and distinct values, and follow the order asked for](writer/annotations_tests.blood)<br>[pruning keeps every matching row for each type and order](reader/fetch_tests.blood) |
| `Statistics.distinct_count` | yes | yes | [statistics count NaNs and distinct values, and follow the order asked for](writer/annotations_tests.blood) |
| `is_max_value_exact` / `is_min_value_exact`, with truncated bounds | yes | yes | [long bounds are cut and marked, and signed integers keep the older fields](writer/annotations_tests.blood) |
| `Statistics.nan_count` | yes | yes | [statistics count NaNs and distinct values, and follow the order asked for](writer/annotations_tests.blood) |
| `SizeStatistics.unencoded_byte_array_data_bytes` | yes | yes | [size statistics and page indexes count levels, bytes and NaNs](writer/annotations_tests.blood) |
| `SizeStatistics.repetition_level_histogram` | yes | yes | [size statistics and page indexes count levels, bytes and NaNs](writer/annotations_tests.blood) |
| `SizeStatistics.definition_level_histogram` | yes | yes | [size statistics and page indexes count levels, bytes and NaNs](writer/annotations_tests.blood) |
| `GeospatialStatistics.bbox` (`BoundingBox` X, Y, Z, M, and antimeridian wraparound) | yes | yes | [statistics computed here match the ones in official files](geo_tests.blood)<br>[bounds cover every axis, skip NaN and ignore bad WKB](geo_tests.blood)<br>[written files carry geospatial statistics that prune row groups](geo_tests.blood) |
| `GeospatialStatistics.geospatial_types` | yes | yes | [statistics computed here match the ones in official files](geo_tests.blood)<br>[written files carry geospatial statistics that prune row groups](geo_tests.blood) |

## Column orders (`ColumnOrder`)

| Feature | Read | Write | Test |
|---|---|---|---|
| `TYPE_ORDER`, signed integers, dates, times, timestamps | yes | yes | [bounds follow each order](encoding/encode_tests.blood)<br>[pruning keeps every matching row for each type and order](reader/fetch_tests.blood) |
| `TYPE_ORDER`, unsigned integers | yes | yes | [bounds follow each order](encoding/encode_tests.blood)<br>[pruning keeps every matching row for each type and order](reader/fetch_tests.blood) |
| `TYPE_ORDER`, unsigned byte-wise | yes | yes | [long bounds are cut and marked, and signed integers keep the older fields](writer/annotations_tests.blood)<br>[pruning keeps every matching row for each type and order](reader/fetch_tests.blood) |
| `TYPE_ORDER`, decimals on all carriers | yes | yes | [pruning keeps every matching row for each type and order](reader/fetch_tests.blood)<br>[pruning works for annotations that need their own length](reader/fetch_tests.blood)<br>[bounds follow each order](encoding/encode_tests.blood) |
| `TYPE_ORDER`, 12-byte timestamps | yes | yes | [pruning works for annotations that need their own length](reader/fetch_tests.blood) |
| `TYPE_ORDER`, booleans | yes | yes | [pruning keeps every matching row for each type and order](reader/fetch_tests.blood) |
| `TYPE_ORDER`, `FLOAT`, `DOUBLE`, `FLOAT16`, with NaN and signed-zero rules | yes | yes | [float bounds leave out NaN and widen zeros](encoding/encode_tests.blood)<br>[statistics count NaNs and distinct values, and follow the order asked for](writer/annotations_tests.blood)<br>[pruning keeps every matching row for each type and order](reader/fetch_tests.blood)<br>[pruning works for annotations that need their own length](reader/fetch_tests.blood) |
| `IEEE_754_TOTAL_ORDER` | yes | yes | [statistics count NaNs and distinct values, and follow the order asked for](writer/annotations_tests.blood)<br>[float bounds leave out NaN and widen zeros](encoding/encode_tests.blood)<br>[pruning keeps every matching row for each type and order](reader/fetch_tests.blood) |
| `INT96_TIMESTAMP_ORDER` | yes | yes | [pruning keeps every matching row for each type and order](reader/fetch_tests.blood) |
| No statistics for types whose order is undefined | yes | yes | [statistics count NaNs and distinct values, and follow the order asked for](writer/annotations_tests.blood)<br>[an annotation the reader doesn't know is ignored with its statistics](writer/annotations_tests.blood) |

## Page index

| Feature | Read | Write | Test |
|---|---|---|---|
| `OffsetIndex`, `PageLocation` | yes | yes | [page indexes describe every page](writer/writer_tests.blood)<br>[batches and fetched columns match whole columns in every test file](reader/fetch_tests.blood) |
| `OffsetIndex.unencoded_byte_array_data_bytes` | yes | yes | [size statistics and page indexes count levels, bytes and NaNs](writer/annotations_tests.blood) |
| `ColumnIndex` `null_pages`, `min_values`, `max_values` | yes | yes | [page indexes describe every page](writer/writer_tests.blood)<br>[pruning keeps every matching row for each type and order](reader/fetch_tests.blood) |
| `BoundaryOrder` `UNORDERED`, `ASCENDING`, `DESCENDING` | yes | yes | [page bounds state their order](writer/annotations_tests.blood)<br>[sorted data lets a lookup read one page](reader/fetch_tests.blood) |
| `ColumnIndex.null_counts` | yes | yes | [page indexes describe every page](writer/writer_tests.blood) |
| `ColumnIndex` level histograms | yes | yes | [size statistics and page indexes count levels, bytes and NaNs](writer/annotations_tests.blood) |
| `ColumnIndex.nan_counts` | yes | yes | [statistics count NaNs and distinct values, and follow the order asked for](writer/annotations_tests.blood) |

## Bloom filters

| Feature | Read | Write | Test |
|---|---|---|---|
| `BloomFilterHeader` (`BLOCK`, `XXHASH`, `UNCOMPRESSED`) | yes | yes | [a bloom filter holds every value written](writer/writer_tests.blood)<br>[bloom filters from parquet-testing hold their values](reader/fetch_tests.blood) |
| Split-block filter, XXH64 seed 0 | yes | yes | [a bloom filter holds every value written](writer/writer_tests.blood)<br>[bloom filters from parquet-testing hold their values](reader/fetch_tests.blood) |
| `ColumnMetaData.bloom_filter_offset` / `bloom_filter_length` | yes | yes | [a bloom filter holds every value written](writer/writer_tests.blood)<br>[bloom filters from parquet-testing hold their values](reader/fetch_tests.blood) |

## File, row-group and column metadata

| Feature | Read | Write | Test |
|---|---|---|---|
| `FileMetaData.version` 1 and 2 | yes | yes | [footer options are stored and read back](writer/annotations_tests.blood) |
| `FileMetaData.schema` | yes | yes | [every logical type is written with its converted type and values](writer/annotations_tests.blood) |
| `FileMetaData.num_rows` | yes | yes | [every type, encoding and codec round-trips in V1 pages](writer/writer_tests.blood) |
| `FileMetaData.row_groups` | yes | yes | [batches gather into row groups of the chosen size](writer/writer_tests.blood) |
| `FileMetaData.key_value_metadata` | yes | yes | [footer options are stored and read back](writer/annotations_tests.blood) |
| `FileMetaData.created_by` | yes | yes | [footer options are stored and read back](writer/annotations_tests.blood) |
| `FileMetaData.column_orders` | yes | yes | [statistics count NaNs and distinct values, and follow the order asked for](writer/annotations_tests.blood) |
| `FileMetaData.encryption_algorithm` / `footer_signing_key_metadata` | yes | yes | [every mix of cipher, key size, footer and page version round-trips](crypto/crypto_tests.blood)<br>[every official encrypted file decrypts to the same rows](crypto/crypto_tests.blood) |
| `RowGroup.columns` | yes | yes | [batches gather into row groups of the chosen size](writer/writer_tests.blood)<br>[every type, encoding and codec round-trips in V1 pages](writer/writer_tests.blood) |
| `RowGroup.total_byte_size` / `total_compressed_size` | yes | yes | [footer options are stored and read back](writer/annotations_tests.blood) |
| `RowGroup.num_rows` | yes | yes | [batches gather into row groups of the chosen size](writer/writer_tests.blood)<br>[footer options are stored and read back](writer/annotations_tests.blood) |
| `RowGroup.sorting_columns` (`SortingColumn`) | yes | yes | [footer options are stored and read back](writer/annotations_tests.blood) |
| `RowGroup.file_offset` | yes | yes | [footer options are stored and read back](writer/annotations_tests.blood) |
| `RowGroup.ordinal` | yes | yes | [footer options are stored and read back](writer/annotations_tests.blood) |
| `ColumnChunk.file_path`, external chunks | yes | yes | [a summary file leads to the rows of its data files](io/file_tests.blood) |
| `ColumnChunk.file_offset` (deprecated) | yes | yes | [footer options are stored and read back](writer/annotations_tests.blood) |
| `ColumnChunk.meta_data` | yes | yes | [every type, encoding and codec round-trips in V1 pages](writer/writer_tests.blood)<br>[footer options are stored and read back](writer/annotations_tests.blood) |
| `ColumnChunk` index offsets and lengths | yes | yes | [page indexes describe every page](writer/writer_tests.blood) |
| `ColumnChunk.crypto_metadata` / `encrypted_column_metadata` | yes | yes | [every mix of cipher, key size, footer and page version round-trips](crypto/crypto_tests.blood)<br>[every official encrypted file decrypts to the same rows](crypto/crypto_tests.blood) |
| `ColumnMetaData` `type`, `encodings`, `path_in_schema`, `codec`, `num_values`, sizes, page offsets | yes | yes | [footer options are stored and read back](writer/annotations_tests.blood)<br>[every type, encoding and codec round-trips in V1 pages](writer/writer_tests.blood) |
| `ColumnMetaData.key_value_metadata` | yes | yes | [page headers list every page with its statistics](reader/inspect_tests.blood) |
| `ColumnMetaData.encoding_stats` (`PageEncodingStats`) | yes | yes | [a dictionary falls back once it's too large](writer/writer_tests.blood) |
| `dictionary_page_offset = 0` tolerated | yes | n/a | [only parquet-mr before 1.2.9 leaves out the dictionary header](reader/column_tests.blood)<br>[every parquet-testing file decodes to the recorded values](fixture_tests.blood) |
| Binary protocol extensions (field 32767) | yes | yes | [footer options are stored and read back](writer/annotations_tests.blood) |
| `_metadata` and `_common_metadata` summary files | yes | yes | [a summary file leads to the rows of its data files](io/file_tests.blood) |

## Modular encryption

Blood's cryptography is unaudited.

| Feature | Read | Write | Test |
|---|---|---|---|
| `AES_GCM_V1` | yes | yes | [every mix of cipher, key size, footer and page version round-trips](crypto/crypto_tests.blood)<br>[every official encrypted file decrypts to the same rows](crypto/crypto_tests.blood) |
| `AES_GCM_CTR_V1` | yes | yes | [every mix of cipher, key size, footer and page version round-trips](crypto/crypto_tests.blood)<br>[every official encrypted file decrypts to the same rows](crypto/crypto_tests.blood) |
| 128, 192 and 256-bit keys | yes | yes | [every mix of cipher, key size, footer and page version round-trips](crypto/crypto_tests.blood) |
| Encrypted footer (`PARE`, `FileCryptoMetaData`) | yes | yes | [every mix of cipher, key size, footer and page version round-trips](crypto/crypto_tests.blood)<br>[every official encrypted file decrypts to the same rows](crypto/crypto_tests.blood) |
| Signed plaintext footer | yes | yes | [every mix of cipher, key size, footer and page version round-trips](crypto/crypto_tests.blood)<br>[every official encrypted file decrypts to the same rows](crypto/crypto_tests.blood) |
| `EncryptionWithFooterKey` | yes | yes | [every mix of cipher, key size, footer and page version round-trips](crypto/crypto_tests.blood)<br>[every official encrypted file decrypts to the same rows](crypto/crypto_tests.blood) |
| `EncryptionWithColumnKey`, per-column keys | yes | yes | [every mix of cipher, key size, footer and page version round-trips](crypto/crypto_tests.blood)<br>[every official encrypted file decrypts to the same rows](crypto/crypto_tests.blood) |
| Files that mix encrypted and plaintext columns | yes | yes | [every mix of cipher, key size, footer and page version round-trips](crypto/crypto_tests.blood)<br>[every official encrypted file decrypts to the same rows](crypto/crypto_tests.blood) |
| AAD prefix, stored | yes | yes | [every mix of cipher, key size, footer and page version round-trips](crypto/crypto_tests.blood)<br>[every official encrypted file decrypts to the same rows](crypto/crypto_tests.blood) |
| AAD prefix supplied by the reader (`supply_aad_prefix`) | yes | yes | [every mix of cipher, key size, footer and page version round-trips](crypto/crypto_tests.blood)<br>[a wrong key, a wrong prefix or a missing key is refused](crypto/crypto_tests.blood)<br>[every official encrypted file decrypts to the same rows](crypto/crypto_tests.blood) |
| AAD suffix for all ten module types | yes | yes | [a module can't stand in for another](crypto/crypto_tests.blood)<br>[every mix of cipher, key size, footer and page version round-trips](crypto/crypto_tests.blood) |
| Encrypted column and offset indexes | yes | yes | [every mix of cipher, key size, footer and page version round-trips](crypto/crypto_tests.blood) |
| Encrypted bloom filters | yes | yes | [encrypted bloom filters hold the official file's values](crypto/crypto_tests.blood)<br>[every mix of cipher, key size, footer and page version round-trips](crypto/crypto_tests.blood) |
| Key metadata for the footer and columns | yes | yes | [every mix of cipher, key size, footer and page version round-trips](crypto/crypto_tests.blood)<br>[a file with external key material opens once its keys are known](crypto/crypto_tests.blood) |
| Per-key invocation limit | n/a | yes | [nonces never repeat and stop at the limit](crypto/crypto_tests.blood) |

## Data APIs (feature matrix)

| Feature | Read | Write | Test |
|---|---|---|---|
| Column values and nulls, by row group | yes | yes | [every parquet-testing file decodes to the recorded values](fixture_tests.blood)<br>[files are written and read piece by piece](io/file_tests.blood) |
| Dictionary codes, including mixed encodings | yes | n/a | [codes stand for the same values in every test file](reader/codes_tests.blood)<br>[codes cover values outside the dictionary and dictionaries that repeat an entry](reader/codes_tests.blood) |
| Statistics and filters on supported scalar leaves | yes | n/a | [the query functions agree with the values in every encoding and codec](reader/query_tests.blood)<br>[the flat columns of a nested file can be queried](reader/query_tests.blood) |
| Refusing invalid encodings and rolling back a failed row group | n/a | yes | [an encoding that a column can't use is refused before anything is written](writer/writer_tests.blood)<br>[a row group that fails to write leaves nothing behind](writer/writer_tests.blood) |
| Batched reads | yes | n/a | [batches and fetched columns match whole columns in every test file](reader/fetch_tests.blood) |
| Reading select columns only | yes | n/a | [projection reads only the named fields](fixture_tests.blood) |
| Row selection | yes | n/a | [a row selection returns the same rows as a full read](fixture_tests.blood)<br>[batches and fetched columns match whole columns in every test file](reader/fetch_tests.blood) |
| Row-group pruning using statistics | yes | n/a | [pruning keeps every matching row for each type and order](reader/fetch_tests.blood) |
| Row-group pruning using bloom filters | yes | n/a | [pruning keeps every matching row for each type and order](reader/fetch_tests.blood)<br>[bloom filters from parquet-testing hold their values](reader/fetch_tests.blood) |
| Row-group pruning using dictionary pages | yes | n/a | [pruning keeps every matching row for each type and order](reader/fetch_tests.blood) |
| Page pruning using statistics | yes | n/a | [pruning keeps every matching row for each type and order](reader/fetch_tests.blood)<br>[sorted data lets a lookup read one page](reader/fetch_tests.blood) |
| Page pruning using a row survival mask | yes | n/a | [pruning keeps every matching row for each type and order](reader/fetch_tests.blood)<br>[sorted data lets a lookup read one page](reader/fetch_tests.blood) |
| Selective page reads | yes | n/a | [sorted data lets a lookup read one page](reader/fetch_tests.blood) |
| Late materialization | yes | n/a | [sorted data lets a lookup read one page](reader/fetch_tests.blood) |
| Caller-driven scan (the caller fetches byte ranges) | yes | n/a | [batches and fetched columns match whole columns in every test file](reader/fetch_tests.blood)<br>[sorted data lets a lookup read one page](reader/fetch_tests.blood) |
| Positioned reads without the whole file in memory | yes | n/a | [files are written and read piece by piece](io/file_tests.blood) |
| Streaming row-group writes | n/a | yes | [output taken early joins up into the same file](writer/writer_tests.blood)<br>[files are written and read piece by piece](io/file_tests.blood) |
| Row-group size, page size, encoding, codec, page version, per column | n/a | yes | [every type, encoding and codec round-trips in V1 pages](writer/writer_tests.blood)<br>[batches gather into row groups of the chosen size](writer/writer_tests.blood)<br>[a dictionary falls back once it's too large](writer/writer_tests.blood) |
| Caller-raised size limits | yes | n/a | [limits refuse large pages and row groups until the caller raises them](codec_tests.blood) |

## Arrow conversion (`parquet.arrow`)

| Feature | Read | Write | Test |
|---|---|---|---|
| Flat types | yes | yes | [every type that PyArrow writes comes back as PyArrow holds it](arrow/arrow_tests.blood)<br>[every readable file converts and survives the way back](arrow/arrow_tests.blood)<br>[seconds, intervals and dictionaries of numbers are stored](arrow/arrow_tests.blood) |
| Structs, lists, maps | yes | yes | [every type that PyArrow writes comes back as PyArrow holds it](arrow/arrow_tests.blood)<br>[every readable file converts and survives the way back](arrow/arrow_tests.blood) |
| Dictionary arrays | yes | yes | [every type that PyArrow writes comes back as PyArrow holds it](arrow/arrow_tests.blood)<br>[seconds, intervals and dictionaries of numbers are stored](arrow/arrow_tests.blood) |
| `ARROW:schema` metadata | yes | yes | [every type that PyArrow writes comes back as PyArrow holds it](arrow/arrow_tests.blood)<br>[logical types without an Arrow type keep their meaning through field metadata](arrow/arrow_tests.blood) |

## Rows marked n/a

- **`INDEX_PAGE`, write**: `IndexPageHeader` is an empty struct marked `TODO` in `parquet.thrift`, and nothing
  defines the page's contents. Readers skip such a page.
- **Legacy lists, legacy maps and unannotated repeated fields, write**: LogicalTypes.md gives these rules only for
  reading old files, and asks writers for the standard layouts. The writer still accepts a schema that has them.
- **Unrecognized annotations, write**: there is nothing to write for a type this package doesn't know.
- **V1 pages that start inside a row, write**: the writer always starts pages at a row, which the page index needs.
- **`dictionary_page_offset = 0`, write**: this is a mistake that old versions of parquet-mr made.
- **Per-key invocation limit, read**: only the writer uses up nonces.
- **Data APIs**: each one belongs to reading or to writing.

## Choices where the format leaves room

- The deprecated `LZ4` codec and `LZO` are written with Hadoop's block framing. The format never defined either one.
- Pages that use a dictionary are labelled `RLE_DICTIONARY`, unless a column asks for `PLAIN_DICTIONARY`.
- Slots of empty lists count as nulls in `null_count`, because the format defines stored values as
  `num_values - num_nulls`.
- Shredded variants that break the shredding rules are read when parquet-testing documents a value for them. A
  non-object with both `value` and `typed_value` is refused.
- A `GEOGRAPHY` column gets a bounding box only when it holds nothing but points, since an edge can reach past its ends.
- The writer refuses an annotation its column can't carry. That includes two parquet-testing files,
  `int32_with_uuid_logical_type` and `unknown-logical-type`, which can be read but not copied.

## Checks against other readers

Compared with PyArrow 27.0.0 and DuckDB 2.0.1 on 2026-12-24. The scripts aren't part of this repository.

| Check | Result |
|---|---|
| Values of the parquet-testing files, read here and by PyArrow | 382,786 leaf values compared, no unexplained difference |
| Files rewritten here in rotating encodings, codecs and page versions | PyArrow read 1,184 with the same values and DuckDB 1,198 |
| Encrypted files written here | PyArrow read 1,035 with the same values; 120 of 120 wrong keys were refused |
| parquet-testing files converted to Arrow | 75 with the same values as PyArrow |
| 4,440 damaged copies of test files | no crash, no timeout, none over 600 MB of memory |

Checked again on 2026-12-26, after the multi-core functions and faster loops were added:

| Check | Result |
|---|---|
| 390 dumps and rewrites of test files, before and after | the same bytes |
| A 4-million-row table and a million-row list table, rewritten in six codecs and both page versions | PyArrow read all 24 with the same values, and DuckDB the 8 it was given |
| 709,600 damaged copies of 234 files, read on one thread and on many | no crash, and always the same outcome |

What differed:

- PyArrow returns no rows for `empty_data_pages_v1` and `empty_data_pages_v2`, which hold three. This is behind
  all 32 rewritten files that differ in PyArrow.
- PyArrow reads files whose page checksums are wrong. This package refuses them unless `verify_crc` is off.
- PyArrow wraps a timestamp in `int96_from_spark` that doesn't fit in 64-bit nanoseconds.
- DuckDB can't read 18 rewritten files, because it lacks `BYTE_STREAM_SPLIT` for fixed-length bytes and
  `DELTA_LENGTH_BYTE_ARRAY` for decimals. It also fails on this package's `ALP` pages, which PyArrow reads.
- DuckDB reads few encrypted files from either writer. It supports neither `AES_GCM_CTR_V1` nor AAD prefixes.
- Neither one reads `BIT_PACKED` levels as Encodings.md describes them, so ask for those only for older readers.

Not checked by another Parquet reader:

- **`LZO` files**: Arrow C++, DuckDB and arrow-rs don't support the codec. The compressed blocks were checked in both
  directions with liblzo2 2.10.
- **`BIT_PACKED` levels with more than one bit**: checked against the example in Encodings.md.
- **`flba12_timestamp`**: neither reader can open it, so its values were checked against parquet-testing's notes.
- **parquet-java**: no Java runtime was available, so it has read none of these files.
