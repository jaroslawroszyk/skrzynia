# Skrzynia

An archive format with fast access to individual files: zstd-compressed blocks and an index at the end of the file.

## Why

A `tar.zst` is usually one continuous stream, so extracting a single file means decompressing everything before it. ZIP has an index but compresses each file separately, which works poorly for many small files. Skrzynia aims to combine shared compression with random access.
