# brotli

Pure-Blood RFC 7932 Brotli decoder and encoder with no capabilities and no FFI.

## Key exports

- `Error` (`Truncated`, `InvalidStream`, `OutputTooLarge`, `TrailingGarbage`), `DEFAULT_MAX_OUT` (`67_108_864`), and `Bits` (bit-stream reader) live in `brotli.blood`
- `decompress(input: [u8], max_out: u64) -> Vec<u8> fails { Error }` and `decompress_into(input: [u8], max_out: u64, mut out: Vec<u8>) -> u64 fails { Error }` live in `brotli/decode.blood` (alongside `fast`, `huffman`, `state`, and `tables` under `brotli/`)
- `compress(src: [u8]) -> Vec<u8>` and `compress_into(src: [u8], mut out: Vec<u8>) -> u64` live in `brotli/encode.blood`. The encoder has one setting: a 4 MiB window, hash-chain matching and prefix codes fitted to each 256 KiB. It doesn't use context modelling or the static dictionary, so the reference encoder's higher levels compress text further.

## Tests

```sh
blood check pkg/brotli/
blood test pkg/brotli/
```
