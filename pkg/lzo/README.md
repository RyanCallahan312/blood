# lzo

Pure-Blood LZO1X blocks: a decoder for every LZO1X level and an encoder like LZO1X-1. No capabilities,
no FFI and no `unsafe`. It was written from the stream description in the Linux kernel's
`Documentation/staging/lzo.rst`, not from the GPL sources.

- `decompress_block(src, max_out)` and `decompress_block_into(src, max_out, mut out)` decode one block and
  refuse output longer than `max_out`.
- `compress_block(src)` and `compress_block_into(src, mut scratch, mut out)` encode one block. The scratch
  table can be reused from call to call.

A block has no header or length, so callers store the decoded size themselves. Container formats such as
`.lzo` files and Hadoop's block framing are left to the caller.

The tests decode blocks made by liblzo2 at levels 1 and 9.

```sh
blood test pkg/lzo/
```
