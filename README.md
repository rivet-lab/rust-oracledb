# rivet-oracledb

An unofficial fork of [rust-oracledb](https://github.com/oracle/rust-oracledb),
the pure Rust driver for Oracle Database written and maintained by Oracle. It is
published for [rivet](https://github.com/rivet-lab/rivet), which needs two
changes that no release of the driver holds yet. It is not made, endorsed or
supported by Oracle.

**Use the official [`oracledb`](https://crates.io/crates/oracledb) crate unless
you need one of these changes.** This crate ends when an official release holds
them.

## Changes

Version 26.0.0-beta.7 is Oracle's 26.0.0-beta.7 with:

- `Cursor::stream()`, which hands rows to a consumer while the response that
  carries them is still arriving, and `Cursor::set_fetch_array_size()`, which
  changes the size of the following fetches. Changed files: `src/client/mod.rs`,
  `src/cursor.rs`, `src/response/mod.rs`, `src/row_sink.rs`,
  `src/statement/mod.rs` and `src/statement/public.rs`.
- A socket read that a signal interrupts is repeated
  ([oracle/rust-oracledb#120](https://github.com/oracle/rust-oracledb/issues/120)).
  Changed file: `src/transport.rs`.
- The package name, this file and the list of packaged files. The library keeps
  the name `oracledb`, so code that uses the official crate compiles unchanged.

## Use

```toml
[dependencies]
oracledb = { package = "rivet-oracledb", version = "=26.0.0-beta.7" }
```

The rest of the driver is described in the
[official documentation](https://docs.rs/oracledb).

## Problems

Report a problem of the two changes, or one you are not sure about, to
[rivet](https://github.com/rivet-lab/rivet/issues). Report a problem that the
official crate has too to [Oracle](https://github.com/oracle/rust-oracledb/issues).

## License

Copyright (c) 2026, Oracle and/or its affiliates. The driver and the changes are
licensed under the Universal Permissive License 1.0 or the Apache License 2.0, at
your choice. See `LICENSE.txt` and `NOTICE.txt`.
