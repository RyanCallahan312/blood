# Parquet test files

These files come from [apache/parquet-testing](https://github.com/apache/parquet-testing) at commit `dd09f3582a7aa86ad6cc6d8445972c845b7b9698`, under the Apache License 2.0. The top level holds every file in `data` and `data/geospatial` smaller than 100 KB, `shredded_variant` holds that directory, `variant` the binary values of the directory with that name, `encrypted` holds the `*.parquet.encrypted` files, with those from `data/aes256` prefixed `aes256_`, and `bad` holds `bad_data`.

`fixture_tests.blood` keeps a CRC-32 of each file's decoded levels and values. They were recorded after comparing the values with PyArrow 27.0.0, except where noted there.
