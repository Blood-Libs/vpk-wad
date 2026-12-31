# Changelog

## v0.1.0 — Initial Release

- Implemented pure-Blood (`caps: []`, `0 unsafe`, zero external dependencies) game asset archive codec (`vpk_wad`) covering Valve VPK v1 & v2, id Tech Doom WAD (`IWAD`/`PWAD`), and Quake PAK (`PACK`).
- Added Valve VPK v1 & v2 parser (`vpk.blood`): 12B/28B headers, zero-allocation 3-level tree iterator `VpkEntryIter` (`@derive(Copy)`), `" "` root/extensionless handling, `0xFFFF` terminator and path-traversal validation, zero-copy inline preload + `0x7FFF` embedded slices, IEEE CRC-32 verification via `std.hash.crc32`, VPK v2 `VpkArchiveMd5Iter`, `VpkOtherMd5`, `VpkSignatureSection`, `VpkView.verify_v2_md5`, and deterministic binary-search `VpkArchive`.
- Added pure-Blood RFC 1321 MD5 (`md5.blood`) for VPK v2 `ArchiveMd5` and `OtherMd5` integrity verification and generation.
- Added canonical Valve VPK v1 & v2 writer (`vpk_writer.blood`) supporting embedded `0x7FFF` payloads, inline preload splits, external numbered archive entries, real MD5 footers, and optional signature sections.
- Added id Tech Doom WAD (`wad.blood`) zero-allocation parser (`WadView`, `WadLumpIter`), case-insensitive lookup (`find`, `find_from`, `count_named`), marker support, and canonical `WadWriter` (`IWAD` / `PWAD`).
- Added Quake PAK (`pak.blood`) zero-allocation parser (`PakView`, `PakEntryIter`), path-traversal hardening, exact & case-insensitive lookup, and canonical `PakWriter`.
- Verified with 32 BIR VM tests (`failed=0, refused=0`), `@budget(max_heap_allocs: 0)` proofs across `VpkEntryIter`, `WadLumpIter`, and `PakEntryIter`, `std.Tape` property tests, zero-trap fuzzing, and `0 lint findings`.
