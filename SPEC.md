# The Skrzynia format (.skrz)

Status: **draft v0**. Nothing here is stable yet.

## File layout

```text
[Header 32 B] [Block 0] [Block 1] ... [Index] [Footer 48 B]
```

All fixed-width integers are little-endian.

### Header (32 B)

| Offset | Size | Field    | Description  |
|-------:|-----:|----------|--------------|
| 0      | 4    | magic    | ASCII `SKRZ` |
| 4      | 2    | version  | u16          |
| 6      | 4    | flags    | u32          |
| 10     | 22   | reserved | TBD          |

### Block

zstd-compressed data, targeting about 1–4 MiB before compression.

## Security

- Readers reject absolute paths and paths containing `..`.
- Readers validate sizes and offsets from the file before allocating or reading.
- Malformed input results in an error, never a panic.
- Readers reject unknown required flags and ignore unknown optional ones.
