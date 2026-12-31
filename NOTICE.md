# NOTICE

`osc_wire` (`Blood-Libs/osc-wire`) is an independent, clean-room pure Blood
implementation of the Open Sound Control (OSC 1.0 / 1.1) binary wire protocol
and OSC 1.0 address pattern matching specification.

## Upstream Reference Studied

- **Project:** `klingtnet/rosc` (crate `rosc` `0.11.4`, 741K+ downloads on crates.io)
  - **Repository:** <https://github.com/klingtnet/rosc>
  - **Crates.io `rosc 0.11.4` VCS SHA (`.cargo_vcs_info.json`):** `711945b5d75b24a544cb80d8aa0e3d6a3f9dd880`
  - **Original Author / Copyright:** Andreas Linz (`<klingt.net@gmail.com>`) and `rosc` contributors (Copyright (c) 2016 Andreas Linz)
  - **Original License:** Dual-licensed under MIT License / Apache License, Version 2.0 (`MIT/Apache-2.0`)

## Protocol Specifications Referenced

- **Open Sound Control 1.0 Specification** (Matt Wright, CNMAT, UC Berkeley, March 2002):
  <https://opensoundcontrol.stanford.edu/spec-1_0.html>
- **Open Sound Control 1.1 Specification** (Adrian Freed & Andrew Schmeder, CNMAT, 2009):
  <https://opensoundcontrol.stanford.edu/spec-1_1.html>
- **RFC 5905** (Network Time Protocol Version 4 — 64-bit fixed-point timestamp epoch
  `1900-01-01T00:00:00Z` and `2_208_988_800` Unix epoch offset)

## Semantics Implemented

- **Complete OSC 1.0 / 1.1 wire codec:** messages, arbitrarily nested `#bundle`
  containers, TCP 4-byte big-endian length-prefixed framing (`decode_tcp`,
  `decode_tcp_vec`, `encode_tcp`, `encode_into_tcp`), UDP datagram framing
  (`decode_udp`, `decode_udp_exact`), and all 15 OSC scalar type tags (`i`, `f`, `s`,
  `S`, `b`, `h`, `t`, `d`, `c`, `r`, `m`, `T`, `F`, `N`, `I`) plus nested arrays
  (`[...]`), exact 4-byte NUL/zero alignment padding, and anti-DoS depth/size caps.
- **Zero-allocation streaming layer (`cursor.blood`, `writer.blood`):** single-cache-line
  `@derive(Copy)` views (`OscCursor`, `OscPacketView`, `OscMessageView`, `OscBundleView`,
  `OscBundleIter`, `OscArgIter`, `OscArgView`, `TcpFrameView`) and in-place length-patching
  `SliceOscWriter`, verified under `@budget(max_heap_allocs: 0)`.
- **Zero-allocation OSC 1.0 address validation & pattern matching (`address.blood`):**
  literal addresses, `*`, `?`, `[a-z]`, `[!a-z]`, and `{foo,bar}` alternatives with
  linear star-split matching (zero regex dependencies, zero heap allocations).

This repository contains no code copied verbatim from any upstream Rust crate; all Blood
source files are original implementations written in Blood `v0.0.26` and licensed under the
MIT License (see `LICENSE`).
