# Parquet conformance

Status: checklist for `pkg/parquet`, one row per feature of the format.

| Source | Pin |
|---|---|
| [parquet-format](https://github.com/apache/parquet-format) (`parquet.thrift` and the spec documents) | `c71c5eff3c6c9a1ce9352b83693bc589cf299b74` (2026-12-14) |
| [parquet-testing](https://github.com/apache/parquet-testing) | `dd09f3582a7aa86ad6cc6d8445972c845b7b9698` (2026-12-14) |
| [Implementation status](https://parquet.apache.org/docs/file-format/implementationstatus/) | page revision `ef2bde53` (2026-12-01) |

`yes` is supported and tested. `partial` works for some types, or only in the query functions. `no` is
missing. `n/a` has no meaning in that direction, such as writing a legacy list the spec tells writers
not to produce. **Test** names the test that proves the row.

Read: 10 yes, 45 partial, 137 no. Write: 0 yes, 0 partial, 175 no.

## Physical types (`Type`)

| Feature | Read | Write | Test |
|---|---|---|---|
| `BOOLEAN = 0` | no | no |  |
| `INT32 = 1` | partial | no |  |
| `INT64 = 2` | partial | no |  |
| `INT96 = 3` (deprecated) | no | no |  |
| `FLOAT = 4` | no | no |  |
| `DOUBLE = 5` | partial | no |  |
| `BYTE_ARRAY = 6` | partial | no |  |
| `FIXED_LEN_BYTE_ARRAY = 7` | no | no |  |

## Legacy converted types (`ConvertedType`)

Read: mapped to a logical type when `logicalType` is absent. Write: emitted beside the logical type.

| Feature | Read | Write | Test |
|---|---|---|---|
| `UTF8 = 0` | no | no |  |
| `MAP = 1` | no | no |  |
| `MAP_KEY_VALUE = 2` | no | no |  |
| `LIST = 3` | no | no |  |
| `ENUM = 4` | no | no |  |
| `DECIMAL = 5` | no | no |  |
| `DATE = 6` | no | no |  |
| `TIME_MILLIS = 7` | no | no |  |
| `TIME_MICROS = 8` | no | no |  |
| `TIMESTAMP_MILLIS = 9` | no | no |  |
| `TIMESTAMP_MICROS = 10` | no | no |  |
| `UINT_8 = 11` | no | no |  |
| `UINT_16 = 12` | no | no |  |
| `UINT_32 = 13` | no | no |  |
| `UINT_64 = 14` | no | no |  |
| `INT_8 = 15` | no | no |  |
| `INT_16 = 16` | no | no |  |
| `INT_32 = 17` | no | no |  |
| `INT_64 = 18` | no | no |  |
| `JSON = 19` | no | no |  |
| `BSON = 20` | no | no |  |
| `INTERVAL = 21` | no | no |  |

## Logical types (`LogicalType`)

| Feature | Read | Write | Test |
|---|---|---|---|
| 1 `STRING` | no | no |  |
| 2 `MAP` | no | no |  |
| 3 `LIST` | no | no |  |
| 4 `ENUM` | no | no |  |
| 5 `DECIMAL` on `INT32` | no | no |  |
| 5 `DECIMAL` on `INT64` | no | no |  |
| 5 `DECIMAL` on `BYTE_ARRAY` | no | no |  |
| 5 `DECIMAL` on `FIXED_LEN_BYTE_ARRAY` | no | no |  |
| 6 `DATE` | no | no |  |
| 7 `TIME` `MILLIS` (UTC and local) | no | no |  |
| 7 `TIME` `MICROS` (UTC and local) | no | no |  |
| 7 `TIME` `NANOS` (UTC and local) | no | no |  |
| 8 `TIMESTAMP` `MILLIS` (UTC and local) | no | no |  |
| 8 `TIMESTAMP` `MICROS` (UTC and local) | no | no |  |
| 8 `TIMESTAMP` `NANOS` (UTC and local) | no | no |  |
| 8 `TIMESTAMP` on `FIXED_LEN_BYTE_ARRAY(12)` | no | no |  |
| 10 `INTEGER` 8/16/32/64, signed and unsigned | partial | no |  |
| 11 `UNKNOWN` (always null) | no | no |  |
| 12 `JSON` | no | no |  |
| 13 `BSON` | no | no |  |
| 14 `UUID` | no | no |  |
| 15 `FLOAT16` | no | no |  |
| 16 `VARIANT`, unshredded | no | no |  |
| 16 `VARIANT`, shredded | no | no |  |
| 17 `GEOMETRY` (`crs`) | no | no |  |
| 18 `GEOGRAPHY` (`crs`, all five `EdgeInterpolationAlgorithm` values) | no | no |  |
| 19 `FILE` | no | no |  |
| 20 `FINITE_VECTOR` | no | no |  |
| `INTERVAL` (converted type only; logical id 9 is reserved) | no | no |  |
| Unrecognized logical type or type combination: annotation and column order ignored | no | n/a |  |

## Schemas and nesting

| Feature | Read | Write | Test |
|---|---|---|---|
| `REQUIRED = 0` | partial | no |  |
| `OPTIONAL = 1` | partial | no |  |
| `REPEATED = 2` | no | no |  |
| Repetition and definition levels at any depth | no | no |  |
| Structs (plain groups) | no | no |  |
| Three-level lists | no | no |  |
| Maps | no | no |  |
| Legacy list rules 1 to 5 | no | n/a |  |
| Legacy maps: `MAP_KEY_VALUE`, misnamed fields, key-only maps | no | n/a |  |
| Unannotated repeated fields read as required lists | no | n/a |  |
| `SchemaElement.type_length` | partial | no |  |
| `SchemaElement.scale` and `precision` | partial | no |  |
| `SchemaElement.field_id` | partial | no |  |
| `SchemaElement.logicalType` | no | no |  |

## Encodings (`Encoding`)

`GROUP_VAR_INT = 1` was never used and is commented out of the spec, so it has no row.

| Feature | Read | Write | Test |
|---|---|---|---|
| `PLAIN = 0`, every physical type | partial | no |  |
| `PLAIN_DICTIONARY = 2` | partial | no |  |
| `RLE = 3`, levels | partial | no |  |
| `RLE = 3`, booleans | no | no |  |
| `BIT_PACKED = 4`, levels (deprecated) | partial | no |  |
| `DELTA_BINARY_PACKED = 5` | partial | no |  |
| `DELTA_LENGTH_BYTE_ARRAY = 6` | no | no |  |
| `DELTA_BYTE_ARRAY = 7`, `BYTE_ARRAY` and `FIXED_LEN_BYTE_ARRAY` | no | no |  |
| `RLE_DICTIONARY = 8`, every physical type | partial | no |  |
| `BYTE_STREAM_SPLIT = 9`, `FLOAT` and `DOUBLE` | no | no |  |
| `BYTE_STREAM_SPLIT = 9`, `INT32`, `INT64`, `FIXED_LEN_BYTE_ARRAY` | no | no |  |
| `ALP = 10`, `FLOAT` and `DOUBLE` | no | no |  |
| Dictionary fallback within a column chunk | partial | no |  |

## Compression codecs (`CompressionCodec`)

| Feature | Read | Write | Test |
|---|---|---|---|
| `UNCOMPRESSED = 0` | partial | no |  |
| `SNAPPY = 1` | partial | no |  |
| `GZIP = 2`, including multi-member pages | partial | no |  |
| `LZO = 3` | no | no |  |
| `BROTLI = 4` | no | no |  |
| `LZ4 = 5` (deprecated): Hadoop, frame and raw framing | no | no |  |
| `ZSTD = 6` | partial | no |  |
| `LZ4_RAW = 7` | no | no |  |

## Pages (`PageType`, `PageHeader`)

| Feature | Read | Write | Test |
|---|---|---|---|
| `DATA_PAGE = 0`, `DataPageHeader` | partial | no |  |
| `INDEX_PAGE = 1`, `IndexPageHeader`: the spec leaves the body undefined; readers skip it | partial | n/a |  |
| `DICTIONARY_PAGE = 2`, `DictionaryPageHeader` | partial | no |  |
| `DictionaryPageHeader.is_sorted` | partial | no |  |
| `DATA_PAGE_V2 = 3`, `DataPageHeaderV2` | partial | no |  |
| `DataPageHeaderV2.is_compressed = false` | partial | no |  |
| `PageHeader.crc` | no | no |  |
| Page-header `statistics` (V1 and V2) | no | no |  |
| V1 pages that start inside a row | no | n/a |  |

## Statistics

| Feature | Read | Write | Test |
|---|---|---|---|
| `Statistics.min` / `max` (deprecated) | partial | no |  |
| `Statistics.min_value` / `max_value` | partial | no |  |
| `Statistics.null_count` | partial | no |  |
| `Statistics.distinct_count` | partial | no |  |
| `is_max_value_exact` / `is_min_value_exact`, with truncated bounds | partial | no |  |
| `Statistics.nan_count` | no | no |  |
| `SizeStatistics.unencoded_byte_array_data_bytes` | no | no |  |
| `SizeStatistics.repetition_level_histogram` | no | no |  |
| `SizeStatistics.definition_level_histogram` | no | no |  |
| `GeospatialStatistics.bbox` (`BoundingBox` X, Y, Z, M, and antimeridian wraparound) | no | no |  |
| `GeospatialStatistics.geospatial_types` | no | no |  |

## Column orders (`ColumnOrder`)

| Feature | Read | Write | Test |
|---|---|---|---|
| `TYPE_ORDER`, signed integers, dates, times, timestamps | partial | no |  |
| `TYPE_ORDER`, unsigned integers | no | no |  |
| `TYPE_ORDER`, unsigned byte-wise | partial | no |  |
| `TYPE_ORDER`, decimals on all carriers | no | no |  |
| `TYPE_ORDER`, 12-byte timestamps | no | no |  |
| `TYPE_ORDER`, booleans | no | no |  |
| `TYPE_ORDER`, `FLOAT`, `DOUBLE`, `FLOAT16`, with NaN and signed-zero rules | partial | no |  |
| `IEEE_754_TOTAL_ORDER` | no | no |  |
| `INT96_TIMESTAMP_ORDER` | no | no |  |
| No statistics for types whose order is undefined | partial | no |  |

## Page index

| Feature | Read | Write | Test |
|---|---|---|---|
| `OffsetIndex`, `PageLocation` | no | no |  |
| `OffsetIndex.unencoded_byte_array_data_bytes` | no | no |  |
| `ColumnIndex` `null_pages`, `min_values`, `max_values` | no | no |  |
| `BoundaryOrder` `UNORDERED`, `ASCENDING`, `DESCENDING` | no | no |  |
| `ColumnIndex.null_counts` | no | no |  |
| `ColumnIndex` level histograms | no | no |  |
| `ColumnIndex.nan_counts` | no | no |  |

## Bloom filters

| Feature | Read | Write | Test |
|---|---|---|---|
| `BloomFilterHeader` (`BLOCK`, `XXHASH`, `UNCOMPRESSED`) | no | no |  |
| Split-block filter, XXH64 seed 0 | no | no |  |
| `ColumnMetaData.bloom_filter_offset` / `bloom_filter_length` | no | no |  |

## File, row-group and column metadata

| Feature | Read | Write | Test |
|---|---|---|---|
| `FileMetaData.version` 1 and 2 | yes | no |  |
| `FileMetaData.schema` | partial | no |  |
| `FileMetaData.num_rows` | yes | no |  |
| `FileMetaData.row_groups` | partial | no |  |
| `FileMetaData.key_value_metadata` | yes | no |  |
| `FileMetaData.created_by` | yes | no |  |
| `FileMetaData.column_orders` | partial | no |  |
| `FileMetaData.encryption_algorithm` / `footer_signing_key_metadata` | no | no |  |
| `RowGroup.columns` | partial | no |  |
| `RowGroup.total_byte_size` / `total_compressed_size` | yes | no |  |
| `RowGroup.num_rows` | yes | no |  |
| `RowGroup.sorting_columns` (`SortingColumn`) | no | no |  |
| `RowGroup.file_offset` | yes | no |  |
| `RowGroup.ordinal` | no | no |  |
| `ColumnChunk.file_path`, external chunks | no | no |  |
| `ColumnChunk.file_offset` (deprecated) | yes | no |  |
| `ColumnChunk.meta_data` | partial | no |  |
| `ColumnChunk` index offsets and lengths | no | no |  |
| `ColumnChunk.crypto_metadata` / `encrypted_column_metadata` | no | no |  |
| `ColumnMetaData` `type`, `encodings`, `path_in_schema`, `codec`, `num_values`, sizes, page offsets | yes | no |  |
| `ColumnMetaData.key_value_metadata` | no | no |  |
| `ColumnMetaData.encoding_stats` (`PageEncodingStats`) | no | no |  |
| `dictionary_page_offset = 0` tolerated | yes | n/a |  |
| Binary protocol extensions (field 32767) | partial | no |  |
| `_metadata` and `_common_metadata` summary files | no | no |  |

## Modular encryption

Blood's cryptography is unaudited.

| Feature | Read | Write | Test |
|---|---|---|---|
| `AES_GCM_V1` | no | no |  |
| `AES_GCM_CTR_V1` | no | no |  |
| 128, 192 and 256-bit keys | no | no |  |
| Encrypted footer (`PARE`, `FileCryptoMetaData`) | no | no |  |
| Signed plaintext footer | no | no |  |
| `EncryptionWithFooterKey` | no | no |  |
| `EncryptionWithColumnKey`, per-column keys | no | no |  |
| Files that mix encrypted and plaintext columns | no | no |  |
| AAD prefix, stored | no | no |  |
| AAD prefix supplied by the reader (`supply_aad_prefix`) | no | no |  |
| AAD suffix for all ten module types | no | no |  |
| Encrypted column and offset indexes | no | no |  |
| Encrypted bloom filters | no | no |  |
| Key metadata for the footer and columns | no | no |  |
| Per-key invocation limit | n/a | no |  |

## Data APIs (feature matrix)

| Feature | Read | Write | Test |
|---|---|---|---|
| Column values and nulls, by row group | no | no |  |
| Batched reads | no | n/a |  |
| Reading select columns only | partial | n/a |  |
| Row selection | no | n/a |  |
| Row-group pruning using statistics | partial | n/a |  |
| Row-group pruning using bloom filters | no | n/a |  |
| Row-group pruning using dictionary pages | no | n/a |  |
| Page pruning using statistics | no | n/a |  |
| Page pruning using a row survival mask | no | n/a |  |
| Selective page reads | no | n/a |  |
| Late materialization | partial | n/a |  |
| Caller-driven scan (the caller fetches byte ranges) | no | n/a |  |
| Positioned reads without the whole file in memory | no | n/a |  |
| Streaming row-group writes | n/a | no |  |
| Row-group size, page size, encoding, codec, page version, per column | n/a | no |  |
| Caller-raised size limits | no | n/a |  |

## Arrow conversion (`parquet.arrow`)

| Feature | Read | Write | Test |
|---|---|---|---|
| Flat types | no | no |  |
| Structs, lists, maps | no | no |  |
| Dictionary arrays | no | no |  |
| `ARROW:schema` metadata | no | no |  |
