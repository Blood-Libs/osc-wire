# `osc_wire` — Pure Blood Zero-Alloc Open Sound Control (OSC 1.0 / 1.1) Wire Codec

<!-- blood-libs:install:start -->
> **Install (Blood `v0.0.26`):** `blood pkg add github:Blood-Libs/osc-wire@v0.1.0 --name osc_wire` · Pure Blood (`caps: []`, `0 unsafe`, native + freestanding `wasm32-unknown-unknown`).
<!-- blood-libs:install:end -->

Clean-room, zero-allocation **Open Sound Control (OSC 1.0 / 1.1)** binary wire codec
and address pattern matcher in pure **Blood `v0.0.26`**, with full semantic and
wire-format parity against [`klingtnet/rosc`](https://github.com/klingtnet/rosc)
(`0.11.4`, 741K+ downloads, `MIT/Apache-2.0`).

## Capabilities & Architecture

- **Zero-Allocation Streaming Decoder (`cursor.blood`, `@budget(max_heap_allocs: 0)`):**
  - Compact single-cache-line `@derive(Copy)` views and iterators over `[u8]`:
    `OscCursor`, `OscPacketView`, `OscMessageView`, `OscBundleView`, `OscBundleIter`,
    `OscArgIter`, `OscArgView`, and `TcpFrameView`.
  - Decodes all 15 OSC 1.0 / 1.1 scalar type tags (`i`, `f`, `s`, `S`, `b`, `h`, `t`,
    `d`, `c`, `r`, `m`, `T`, `F`, `N`, `I`) and arbitrarily nested arrays (`[`...`]`)
    in a single streaming pass with SIMD NUL search (`std.bytes.find_byte`), SIMD UTF-8
    validation (`std.bytes.validate_utf8`), strict 4-byte NUL/zero alignment checking
    (configurable via `OscLimits.default()` vs `OscLimits.permissive()`), and anti-DoS
    depth/argument/blob caps.
- **Zero-Allocation Streaming Encoder (`writer.blood`, `@budget(max_heap_allocs: 0)`):**
  - `@derive(Copy)` `SliceOscWriter` writing messages, all typed arguments, arrays,
    nested `#bundle`s, and TCP length-prefixed frames directly into caller-owned
    `mut [u8]` slices with in-place 4-byte length patching (`OscLengthMark`,
    `begin_element`/`end_element`, `begin_tcp_frame`/`end_tcp_frame`).
  - Growable owned encoders (`encode`, `encode_into`, `encode_tcp`, `encode_into_tcp`,
    `encode_string`, `encode_string_into`, `pad`) matching `rosc::encoder`.
- **Owned Ergonomic Layer (`types.blood`, `decoder.blood`):**
  - `OscPacket` (`Message`/`Bundle`), `OscMessage`, `OscBundle`, `OscType`, `OscArray`,
    `OscTime` (64-bit NTP fixed-point with exact integer Unix seconds/nanos and
    zero-alloc ISO-8601 UTC formatting), `OscColor`, `OscMidiMessage`, and `rosc`-parity
    human-readable formatters (`format_osc_type`, `format_osc_message`,
    `format_osc_bundle`, `format_osc_packet`).
  - `decode_udp`, `decode_udp_exact`, `decode_tcp`, `decode_tcp_vec`, plus
    `*_with_limits` variants.
- **Zero-Allocation OSC 1.0 Address Pattern Matcher (`address.blood`, `@budget(max_heap_allocs: 0)`):**
  - `verify_address`, `verify_address_pattern`, `match_osc_address`, `OscAddress`,
    `OscMatcher`, and `@derive(Copy)` `OscMatcherView`.
  - Full OSC 1.0 pattern grammar (`*`, `?`, `[a-z]`, `[!a-z]`, `{foo,bar}`) with linear
    star-split matching and bounded choice backtracking — **zero regex dependencies,
    zero heap allocations, immune to multi-star exponential blowup**.

## Design Highlights

- **Pure & freestanding:** `caps: []`, `0 unsafe`, `0 extern service`, **0 external
  dependencies** (`std` only) — compiles identically on native LLVM, BIR VM, and
  freestanding `wasm32-unknown-unknown` (`0` host imports).
- **Proven zero-allocation hot paths:** streaming decode (`OscCursor`/`OscArgIter`/
  `OscBundleIter`), streaming encode (`SliceOscWriter`), address pattern matching
  (`match_osc_address`/`OscMatcherView`), and ISO-8601 NTP formatting (`OscTime.format_iso8601_into`)
  all pass `@budget(max_heap_allocs: 0)` verification in the Blood BIR VM.
- **Verified & fuzz-hardened:** 60 tests across `osc_wire_tests.blood` and
  `budget_property_tests.blood` porting 100% of `rosc 0.11.4`'s golden hex vectors,
  type/time/display tests, and address matcher tests, plus 5 `@budget(max_heap_allocs: 0)`
  proofs, 5 `std.Tape` property tests, and 3 zero-trap fuzz suites.

## Installation

Add `osc_wire` to your `package.blood`:

```blood
Package {
    name: "my_app"
    src: "."
    deps: [
        Dep { name: "osc_wire", git: "https://github.com/Blood-Libs/osc-wire", tag: "v0.1.0", caps: [] }
    ]
    caps: []
}
```

## Quick Start

### Zero-Allocation Streaming Encode & Decode

```blood
let buf: [u8; 256] = [0u8; 256]
let w: osc_wire.SliceOscWriter = osc_wire.SliceOscWriter.new()
w.write_bundle_header(mut buf, osc_wire.OscTime.immediate())?

let mark: osc_wire.OscLengthMark = w.begin_element(mut buf)?
w.write_message_header(mut buf, "/synth/osc/1/freq", "ifT")?
w.write_int(mut buf, 1i32)?
w.write_float(mut buf, 440.0f32)?
let _ = w.end_element(mut buf, mark)?

let pkt: osc_wire.OscPacketView = osc_wire.parse_packet_view(buf[0u64..w.written_len()])?
if pkt is .Bundle(b) {
    let it: osc_wire.OscBundleIter = b.iter()
    if it.next_packet()? is .Some(.Message(m)) {
        assert osc_wire.match_osc_address("/synth/osc/[0-9]/{freq,phase}", m.addr_bytes())
    }
}
```

### Owned Ergonomic Codec (`decode_udp` / `encode` / `decode_tcp_vec`)

```blood
let args: Vec<osc_wire.OscType> = Vec.new()
args.push(.Int(440i32))
args.push(.Float(0.75f32))
args.push(.Midi(osc_wire.OscMidiMessage.new(0u8, 0x90u8, 60u8, 100u8)))

let pkt: osc_wire.OscPacket = .Message(osc_wire.OscMessage.new("/synth/note", move args))
let wire: Vec<u8> = osc_wire.encode(pkt)?
let (tail, decoded): ([u8], osc_wire.OscPacket) = osc_wire.decode_udp(wire.view_of())?
assert tail.len() == 0u64 && decoded == pkt
```

## Parity & Coverage vs Upstream `rosc 0.11.4`

| Capability | Upstream `rosc 0.11.4` | `osc_wire` `v0.1.0` |
|---|---|---|
| Core types (`OscPacket`, `OscMessage`, `OscBundle`, `OscArray`, `OscTime`, `OscColor`, `OscMidiMessage`) | Yes | Yes |
| OSC 1.0/1.1 tags `i, f, s, b, h, t, d, c, r, m, T, F, N, I, [...]` | Yes | Yes |
| OSC 1.0 alternate symbol tag `S` | No (`BadArg`) | Yes (`OscType.Symbol`, `OscArgView.Symbol`) |
| `decode_udp` / `encode` / `encode_into` / `encode_string` / `pad` | Yes | Yes (+ `decode_udp_exact`, `OscLimits`) |
| TCP length-prefixed `decode_tcp` / `decode_tcp_vec` / `encode_tcp` / `encode_into_tcp` | Messages only in `encode_into_tcp` | Both messages & bundles |
| Zero-alloc streaming `OscCursor` / `OscArgIter` / `OscBundleIter` / `SliceOscWriter` | No (`nom` + `Vec` allocations) | Yes (`@budget(max_heap_allocs: 0)`) |
| Address matching (`*`, `?`, `[a-z]`, `[!a-z]`, `{foo,bar}`) | Requires `std` (`HashSet` + `nom`) | Yes (pure `caps: []`, zero-alloc, freestanding) |
| Anti-DoS limits (`max_depth`, `max_args`, `max_blob_len`, strict NUL padding) | No | Yes (strict default + permissive mode) |
| `OscTime` Unix & ISO-8601 conversions | Requires `std` + `time` crate | Yes (pure integer math + zero-alloc ISO-8601) |
| Network socket I/O examples (`UdpSocket` / `TcpStream`) | Examples only | Out of scope (pure wire codec, `caps: []`) |

## Known Limitations

- Transport sockets (`UDP`/`TCP` I/O) are intentionally omitted so `osc_wire` stays 100% pure
  (`caps: []`) and freestanding on `wasm32-unknown-unknown`; callers feed received byte slices
  to `decode_udp` / `decode_tcp` / `OscCursor` and transmit encoded buffers over their own
  transport layer.
- SLIP framing (OSC 1.1 optional serial transport alternative to OSC 1.0 4-byte length-prefix
  TCP framing) is not implemented in `v0.1.0`.
- `OscTime.to_unix` / `format_iso8601_into` cover NTP timestamps at or after the Unix epoch
  (`1970-01-01T00:00:00Z` through `2036-02-07T06:28:15Z`), matching `rosc 0.11.4`.

## Credits & License

- Licensed under the **MIT License** (see [`LICENSE`](LICENSE)).
- Upstream attribution and specification notes are documented in [`NOTICE.md`](NOTICE.md).
