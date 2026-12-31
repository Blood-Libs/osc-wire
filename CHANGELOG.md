# Changelog

All notable changes to `osc_wire` (`Blood-Libs/osc-wire`) are documented here.

## [0.1.0] - 2026-12-31

### Added
- **Core OSC 1.0 / 1.1 Types & NTP Time (`types.blood`):** `OscPacket`, `OscMessage`,
  `OscBundle`, `OscType` (all 15 scalar tags `i`, `f`, `s`, `S`, `b`, `h`, `t`, `d`, `c`,
  `r`, `m`, `T`, `F`, `N`, `I` plus nested `OscArray`), `OscTime` (NTP 64-bit fixed-point,
  `immediate()`, exact integer Unix conversions, zero-alloc ISO-8601 UTC formatting),
  `OscColor`, `OscMidiMessage`, `OscLimits`, zero-allocation `OscError`/`OscTimeError`,
  exact 4-byte alignment helpers (`pad`, `padded_string_len`, `padded_blob_len`), and
  `rosc`-parity Display formatters.
- **Zero-Allocation Streaming Decoder (`cursor.blood`):** single-cache-line `@derive(Copy)`
  `OscCursor`, `OscPacketView`, `OscMessageView`, `OscBundleView`, `OscBundleIter`,
  `OscArgIter`, `OscArgView`, `TcpFrameView`, `parse_packet_view`, `parse_tcp_frame`, and
  `validate_bundle_view` with SIMD NUL search, SIMD UTF-8 validation, strict NUL/zero
  padding enforcement, and anti-DoS depth/size caps.
- **Zero-Allocation Streaming & Owned Encoders (`writer.blood`):** `@derive(Copy)`
  `SliceOscWriter` with in-place 4-byte length patching (`OscLengthMark`, `begin_element`/
  `end_element`, `begin_tcp_frame`/`end_tcp_frame`), `encode_packet_into_slice`,
  `encode_tcp_into_slice`, plus growable `encode`, `encode_into`, `encode_tcp`,
  `encode_into_tcp`, `encode_string`, and `encode_string_into`.
- **Owned Ergonomic Decoder (`decoder.blood`):** `decode_udp`, `decode_udp_exact`,
  `decode_tcp`, `decode_tcp_vec`, and `*_with_limits` variants.
- **Zero-Allocation OSC 1.0 Address Matcher (`address.blood`):** `is_address_char`,
  `verify_address`, `verify_address_pattern`, `match_osc_address`, `OscAddress`,
  `OscMatcher`, and `@derive(Copy)` `OscMatcherView` supporting `*`, `?`, `[a-z]`,
  `[!a-z]`, and `{foo,bar}` with linear star-split matching and zero regex dependencies.
- **Verification Suite:** 60 tests across `osc_wire_tests.blood` and
  `budget_property_tests.blood` porting 100% of `rosc 0.11.4`'s golden hex vectors,
  type/time/display tests, and address matcher tests, 5 `@budget(max_heap_allocs: 0)`
  proofs, 5 `std.Tape` property tests, and 3 zero-trap fuzz suites.
