# NOTICE

`vpk_wad` (`Blood-Libs/vpk-wad`) is an independent, clean-room pure Blood
implementation of game asset archive containers: Valve VPK v1 & v2 (Source /
Source 2 Engine), id Tech Doom WAD (`IWAD` / `PWAD`), and Quake PAK (`PACK`),
with zero-allocation iterators, IEEE CRC-32 verification, VPK v2 RFC 1321 MD5
integrity sections, and canonical round-trip writers.

## Upstream References Studied

- **Primary Reference:** `roman901/vpk-rs` (crate `vpk` `0.3.1`, MIT License)
  - **Repository:** <https://github.com/roman901/vpk-rs>
  - **Commit SHA studied:** `a99e7edf6bea3fafaafb5ea7870128fadc850dad` (and crates.io release `v0.3.1`)
  - **Original Authors:** Roman Shishkin, Robin Appelman
  - **Original License:** MIT License (`Copyright (c) 2018 Roman Shishkin`)
- **In-Memory Sans-IO Interoperability Reference:** `charles-mills/vformats` (crate `vformats` `0.1.0`, MIT OR Apache-2.0)
  - **Repository:** <https://github.com/charles-mills/vformats>
  - **Original License:** Dual-licensed under MIT OR Apache-2.0

## Specifications Implemented

- **Valve VPK Format (v1 & v2):**
  - Magic `0x55AA1234`, v1 header (12 bytes) and v2 header (28 bytes: `tree_size`,
    `file_data_section_size`, `archive_md5_section_size`, `other_md5_section_size`,
    `signature_section_size`).
  - 3-level NUL-terminated directory tree (`extension -> directory -> filename`)
    with canonical `" "` sentinel for root directory / extensionless files,
    18-byte directory entry records (`crc32`, `preload_bytes`, `archive_index`,
    `entry_offset`, `entry_length`, `terminator = 0xFFFF`), inline preload bytes,
    and `0x7FFF` embedded directory payloads.
  - IEEE 802.3 CRC-32 (`0xEDB88320`, reflected) per-entry verification and VPK v2
    `ArchiveMd5Entry` (28 bytes), `OtherMd5` (48 bytes: `tree_checksum`,
    `archive_md5_checksum`, `whole_file_checksum`), and `SignatureSection`.
- **id Tech Doom WAD (`IWAD` / `PWAD`):**
  - 12-byte header (`IWAD` / `PWAD`, `num_lumps`, `info_table_offset`), 16-byte
    directory lump descriptors (`filepos`, `size`, 8-byte NUL-padded ASCII name),
    0-byte virtual markers, and case-insensitive lookup.
- **Quake PAK (`PACK`):**
  - 12-byte header (`PACK`, `dir_offset`, `dir_size` multiple of 64) and 64-byte
    directory entries (`name[56]` NUL-padded, `offset u32`, `size u32`).

This repository contains no Rust source code copied verbatim from upstream; all
Blood source files are original implementations written in Blood `v0.0.26` and
licensed under the MIT License (see `LICENSE`).
