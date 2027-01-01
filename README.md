# `vpk_wad` — Pure Blood Valve VPK (v1 & v2), Doom WAD & Quake PAK Codec

<!-- blood-libs:header:start -->
<p align="left"><a href="https://github.com/Blood-Libs/vpk-wad/actions/workflows/ci.yml"><img src="https://github.com/Blood-Libs/vpk-wad/actions/workflows/ci.yml/badge.svg" alt="CI"></a> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/blood-v0026.svg" alt="Blood v0.0.26"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/caps-empty.svg" alt="caps: []"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/unsafe-zero.svg" alt="0 unsafe"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/wasm-freestanding.svg" alt="wasm32 0 imports"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/license-mit.svg" alt="MIT"> <a href="https://nerdofertas.com/"><img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/sponsor-nerd-ofertas.svg" alt="sponsor: Nerd Ofertas"></a></p>

> **Install (`Blood v0.0.26`):** `blood pkg add github:Blood-Libs/vpk-wad@v0.1.0 --name vpk_wad`
> **Docs & Benchmarks:** [blood-libs.github.io/vpk-wad/](https://blood-libs.github.io/vpk-wad/) · **Catalog:** [Blood-Libs Catalog](https://github.com/Blood-Libs/.github/blob/main/CATALOG.md) · **All 340 benchmarks:** [Blood-Libs/benchmarks](https://github.com/Blood-Libs/benchmarks) · **Category:** Compression & Integrity

| Target | Blood `v0.0.26` | Rust `1.101` | Delta |
|---|---:|---:|---|
| Native x86_64 | 0.199 ms | 0.197 ms | Rust 1.01× faster |
| WASM32 `Oz` gz | 28.5 KiB | 30.5 KiB | -7% |
| Native ELF / RSS | 159.5 KiB / 2108 KiB | 334.9 KiB / 2168 KiB | -52% ELF |
| LLVM Tests | 32/32 passed (0.93s) | N/A | `0 failed` |
<!-- blood-libs:header:end -->

Clean-room, zero-dependency, zero-allocation game asset archive codec in pure **Blood `v0.0.26`** covering **Valve VPK v1 & v2** (Source / Source 2 Engine), **id Tech Doom WAD** (`IWAD` / `PWAD`), and **Quake PAK** (`PACK`), inspired by `roman901/vpk-rs` (`vpk 0.3.1`).

## Supported Formats & Capabilities

- **Valve VPK v1 & v2 (`vpk.blood`, `vpk_writer.blood`):**
  - Header parsing for v1 (12 B) and v2 (28 B: `tree_size`, `file_data_section_size`, `archive_md5_section_size`, `other_md5_section_size`, `signature_section_size`) with magic `0x55AA1234`.
  - Zero-allocation 3-level tree iterator `VpkEntryIter` (`@derive(Copy)`, proven under `@budget(max_heap_allocs: 0)`): `extension -> directory -> filename -> 18B record + inline preload`, canonical `" "` sentinel handling for root directories and extensionless files, strict `0xFFFF` terminator validation, UTF-8 validation, and traversal-safe path enforcement.
  - Zero-copy embedded payload extraction (`archive_index == 0x7FFF`), inline preload + embedded or external numbered archive (`pak01_NNN.vpk`) reassembly, and hardware/SIMD-accelerated **IEEE 802.3 CRC-32** verification via `std.hash.crc32` (`pclmulqdq` on x86_64, 4-way parallel slicing on `wasm32`).
  - Full VPK v2 footer support: zero-alloc `VpkArchiveMd5Iter` (28 B records), `VpkOtherMd5` (48 B: `tree_checksum`, `archive_md5_checksum`, `whole_file_checksum`), `VpkView.verify_v2_md5` (pure-Blood RFC 1321 MD5 in `md5.blood`), and zero-copy `VpkSignatureSection`.
  - Deterministic O(log N) binary-search `VpkArchive` (immune to HashDoS, zero RNG needed, last-entry override semantics) and canonical round-trip `VpkWriter` (v1 & v2 with preload split, embedded `0x7FFF` data, external archive entries, real MD5 footers, and optional signatures).
- **id Tech Doom WAD (`wad.blood`):**
  - `IWAD` and `PWAD` 12-byte header parsing, zero-allocation `WadLumpIter` (`@derive(Copy)`, `@budget(max_heap_allocs: 0)`), 16-byte lump descriptors, zero-copy `data_slice`, 0-byte map/namespace markers (`E1M1`, `S_START`, `F_END`), case-insensitive ASCII lookup (`WadView.find`, `WadView.find_from`, `WadView.count_named`), and round-trip `WadWriter`.
- **Quake PAK (`pak.blood`):**
  - `"PACK"` 12-byte header parsing (`dir_size % 64 == 0`), 64-byte entry descriptors (`name[56] + offset + size`), zero-allocation `PakEntryIter` (`@derive(Copy)`, `@budget(max_heap_allocs: 0)`), path traversal hardening, exact & case-insensitive lookup, zero-copy `data_slice`, and round-trip `PakWriter`.
- **Hardened & Freestanding (`error.blood`):**
  - Configurable `ArchiveLimits` (`max_input_bytes`, `max_entries`, `max_entry_bytes`, `max_path_bytes`, `max_preload_bytes`, `max_archive_md5_entries`), checked arithmetic on every offset/length, `caps: []`, `0 unsafe`, `0 extern service`, zero external dependencies — compatible with native LLVM, BIR VM, and freestanding `wasm32-unknown-unknown` (0 host imports).

## Installation

Add `vpk_wad` to your `package.blood`:

```blood
Package {
    name: "my_app"
    src: "."
    deps: [
        Dep { name: "vpk_wad", git: "https://github.com/Blood-Libs/vpk-wad", tag: "v0.1.0", caps: [] }
    ]
    caps: []
}
```

## Quick Start

### Zero-Allocation VPK v2 Scan & CRC-32 Verification

```blood
let view: vpk_wad.VpkView = vpk_wad.VpkView.parse(vpk_bytes)?
let it: vpk_wad.VpkEntryIter = view.entries()
let path_buf: [u8; 256] = [0u8; 256]

loop {
    let .Some(entry) = it.next(vpk_bytes)? else { break }
    let path_len: u64 = entry.write_path_into(vpk_bytes, mut path_buf)?
    if entry.is_embedded() {
        entry.verify_crc32_embedded(vpk_bytes)?
        let preload: [u8] = entry.preload_slice(vpk_bytes)
        let body: [u8] = entry.embedded_slice(vpk_bytes)?
        let _ = (path_len, preload.len(), body.len())
    }
}
```

### Writing a Canonical VPK v2 Archive

```blood
let w: vpk_wad.VpkWriter = vpk_wad.VpkWriter.v2()
w.add_file_with_preload("materials/brick/wall01.vmt", vmt_bytes, 16u16)?
w.add_file("scripts/init.lua", lua_bytes)?
let archive_bytes: Vec<u8> = w.finish()?
```

### Doom WAD & Quake PAK Round-Trip

```blood
// Doom IWAD / PWAD
let ww: vpk_wad.WadWriter = vpk_wad.WadWriter.iwad()
ww.add_marker("E1M1")?
ww.add_lump("THINGS", things_bytes)?
let wad_bytes: Vec<u8> = ww.finish()?
let wv: vpk_wad.WadView = vpk_wad.WadView.parse(wad_bytes.view_of())?
let .Some(lump) = wv.find(wad_bytes.view_of(), "things")? else { return }
let payload: [u8] = lump.data_slice(wad_bytes.view_of())?

// Quake PAK
let pw: vpk_wad.PakWriter = vpk_wad.PakWriter.new()
pw.add_file("maps/e1m1.bsp", bsp_bytes)?
let pak_bytes: Vec<u8> = pw.finish()?
let pv: vpk_wad.PakView = vpk_wad.PakView.parse(pak_bytes.view_of())?
let .Some(pak_entry) = pv.find(pak_bytes.view_of(), "MAPS/E1M1.BSP")? else { return }
let bsp_slice: [u8] = pak_entry.data_slice(pak_bytes.view_of())?
```

## Module Overview

| File | Responsibility |
|---|---|
| `error.blood` | `ArchiveError`, `ArchiveLimits`, checked arithmetic, LE readers, path safety checks, CRC-32 IEEE helpers |
| `md5.blood` | Pure-Blood RFC 1321 MD5 streaming & one-shot digest (for VPK v2 `ArchiveMd5` / `OtherMd5`) |
| `vpk.blood` | `VpkHeader`, `VpkEntry` (48 B `Copy`), `VpkEntryIter` (zero-alloc), `VpkView`, `VpkArchive`, v2 MD5 & signature sections |
| `vpk_writer.blood` | Canonical `VpkWriter` for VPK v1 & v2 (embedded `0x7FFF`, preload split, external refs, real MD5 footers, signatures) |
| `wad.blood` | Doom `IWAD` / `PWAD`: `WadHeader`, `WadLump`, `WadLumpIter` (zero-alloc), `WadView`, `WadWriter` |
| `pak.blood` | Quake `PACK`: `PakHeader`, `PakEntry`, `PakEntryIter` (zero-alloc), `PakView`, `PakWriter` |

## Parity vs Upstream (`vpk 0.3.1` & `vformats 0.1.0`)

| Feature | `vpk 0.3.1` | `vformats 0.1.0` | `vpk_wad 0.1.0` | Notes |
|---|---|---|---|---|
| VPK v1 & v2 Header + 3-Level Tree | File path only | In-memory `&[u8]` | In-memory `[u8]` (zero-alloc iter) | Proven `@budget(max_heap_allocs: 0)` |
| Preload + Embedded `0x7FFF` Extraction | Via `std::fs::File` | Borrowed slices | Zero-copy slices + `_into` | External `pak01_NNN.vpk` also supported |
| IEEE CRC-32 Verification | No | Helper exposed | Built-in (`std.hash.crc32`) | PCLMULQDQ on native, 4-way slice on WASM32 |
| VPK v2 `ArchiveMd5`, `OtherMd5`, `Signature` | `OtherMd5` only | Skipped | Full parse + MD5 verification | Genuine RFC 1321 MD5 check & generation |
| VPK v1 & v2 Writer | No | No | Yes (`VpkWriter`) | Canonical sorted tree + CRC-32 + MD5 |
| Doom WAD (`IWAD` / `PWAD`) Reader + Writer | No | No | Yes (`wad.blood`) | Zero-alloc `WadLumpIter` + case-insensitive lookup |
| Quake PAK (`PACK`) Reader + Writer | No | No | Yes (`pak.blood`) | Zero-alloc `PakEntryIter` + path hardening |
| Freestanding `wasm32-unknown-unknown` | No (`File` + `ahash`) | Yes | Yes (0 host imports) | `caps: []`, `0 unsafe`, 0 external deps |

## Known Limitations

- RSA cryptographic verification of VPK v2 `SignatureSection` public keys is outside scope (the raw public key and signature byte slices are exposed zero-copy for external verification).
- Multi-part sibling archive I/O is intentionally sans-IO: callers supply the numbered sibling buffer (`pak01_NNN.vpk`) to `VpkEntry.read_with_external_into`, keeping `caps: []` and freestanding `wasm32` compatibility.
- Respawn Titanfall VPK (LZHAM-compressed) is not implemented.

<!-- blood-libs:benchmarks:start -->
## Benchmarks (Blood `v0.0.26` / pkg `v0.1.0` vs Rust `1.101`)

Measured on Linux x86_64 (AMD Ryzen 9 9950X3D, Ubuntu 24.04 Docker, Clang 18.1.3, LLD/`wasm-ld` 18.1.3, `rustc 1.101.0`, Node.js v22.24.0 V8, `wasm-opt` 108, `gzip -9 -n`) against `vformats` 0.1.0 + `crc32fast` 1.5 using identical fixtures, identical FNV-1a 64-bit output checksums (`4128093850341821938`), ABBA interleaving, and `5×` liveness gates. Full harness and all 228 libraries: [`Blood-Libs/benchmarks`](https://github.com/Blood-Libs/benchmarks).

**Workload:** 225-vpk-wad Benchmark Workload (Valve VPK v2 Tree Walk + Preload/Embedded Extraction + IEEE CRC-32)

| Metric | Blood `v0.0.26` (`0 unsafe`) | Rust `1.101` (`lto=fat`) | Comparison |
|---|---:|---:|---|
| **Native x86_64 speed** (median, 15 ABBA) | 0.199 ms/call | 0.197 ms/call | Rust 1.01× faster |
| **Native Peak RSS** (`/usr/bin/time -v`) | 2108 KiB | 2168 KiB | -3% |
| **Native ELF binary** (stripped release) | 159.5 KiB | 334.9 KiB | -52% |
| **Release build time** (cold) | 2.2s | 3.6s | 1.6× faster Blood build |
| **WASM32 speed** (Node V8, 0 host imports) | 0.254 ms/call | 0.264 ms/call | **Blood 1.04× faster** |
| **WASM32 `speed` size** (raw / `gzip -9 -n`) | 36.8 KiB / **27.5 KiB** | 50.2 KiB / 30.3 KiB | -9% gzip |
| **WASM32 `size + wasm-opt -Oz`** (raw / gz) | 36.9 KiB / **28.5 KiB** | 44.4 KiB / 30.5 KiB | -7% gzip |
| **Native LLVM test suite** (`--engine native`) | `ok listed=0 picked=32 executed=32 passed=32 failed=0 skipped=0 refused=0` (0.93s) | — | 0 failed, 0 refused |

> **Honest note:** Rust leads **1.01×** natively (`0.199 ms` vs `0.197 ms`) and **Blood is 1.04× faster in WASM32** (-7% `Oz` gz), with `0 unsafe`, `caps: []`, -52% native ELF, and -3% Peak RSS.
<!-- blood-libs:benchmarks:end -->

<!-- blood-libs:sponsor:start -->
## Sponsor

<p align="center">
  <a href="https://nerdofertas.com/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/sponsor-strip-dark.svg">
      <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/sponsor-strip-light.svg">
      <img alt="Maintained and sponsored by Nerd Ofertas (nerdofertas.com)" src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/sponsor-strip-light.svg" width="100%">
    </picture>
  </a>
</p>

Maintained and sponsored by [Nerd Ofertas](https://nerdofertas.com/).
<!-- blood-libs:sponsor:end -->

## License & Credits

Licensed under the **MIT License** (see [`LICENSE`](LICENSE) and [`NOTICE.md`](NOTICE.md)).
Inspired by `roman901/vpk-rs` (`vpk`, MIT) and `charles-mills/vformats` (`vformats`, MIT OR Apache-2.0), plus the Valve VPK, id Tech Doom WAD, and Quake PAK specifications.
