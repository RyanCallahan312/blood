# arrow.cabi

The [Arrow C data and stream interfaces](https://arrow.apache.org/docs/format/CDataInterface.html) for Blood's
`pkg/arrow`, for any library that hands Arrow to C or takes it from C. It covers every type `pkg/arrow` has,
nested ones and dictionaries included. [`adbc.cabi`](../../adbc/README.md) is built on it.

| Call | Does |
| --- | --- |
| `export_schema(schema, out)` | Fills an `ArrowSchema`, metadata included. |
| `Lender.lend(batch, out)` | Fills an `ArrowArray`. The buffers are lent, not copied, and the batch lives until C has released every struct made from it. |
| `export_batches(schema, batches, out)` | Fills an `ArrowArrayStream` with batches that are all here already. |
| `import_schema(at)`, `import_batch(array, schema)`, `import_batches(stream)` | Copy what C holds into `arrow`'s own arrays. Views become plain strings and binaries. |
| `release_schema(at)`, `release_array(at)`, `release_stream(at)` | Release what C handed over, as whoever is given it must. |

```blood
provide { std.Unsafe } {
    provide { arrow.cabi.Host, std.sys.Clock.Live } {
        let lender = arrow.cabi.Lender.new()?
        lender.lend(move batch, out)?   // `out` is the address of C's ArrowArray
        lender.close()?                 // C may still hold the batch
    }
}
```

- Build this package in the workspace. Blood refuses `std.Unsafe` in fetched dependencies. A local package
  that calls it needs `allow_ffi: true` on the dependency. Addresses are `u64`; C must supply valid pointers.
- C may release a struct on any thread, and may move a child out of its parent and keep it.
- A bitmap that starts partway into a byte is copied, unless its values start at the same bit.
- Import checks lengths, offsets and child counts against each other. It can't see how long C's buffers really
  are: the interface doesn't say.
- A `cdylib` built with this must not be unloaded while threads that used it are alive. `adbc.cabi` shows how a
  library keeps itself loaded.
