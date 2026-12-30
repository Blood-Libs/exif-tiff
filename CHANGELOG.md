# Changelog

All notable changes to `exif_tiff` are documented in this file.

## [0.1.0] - 2026-12-30

### Added
- **Zero-Allocation Container Prober & JPEG Privacy Sanitizer (`container.blood`, `error.blood`):**
  - `ImageContainer` (`Jpeg`, `Tiff`, `Png`, `WebP`, `Unknown`) and `Span { start, end }` with `detect_container`, `find_exif_payload_span`, `find_iptc_payload_span`, `find_iptc_in_app13_payload`, and `find_xmp_payload_span`, all verified under `@budget(max_heap_allocs: 0)`.
  - Zero-decode scanning across JPEG (`APP1` `"Exif\0\0"` skipping XMP `APP1` and stopping cleanly at `SOS`/`EOI`, plus `APP13` `"Photoshop 3.0\0"` `8BIM` `0x0404`), raw TIFF (`II`/`MM`), PNG (`eXIf` chunk with O(1) chunk skip), and WebP (RIFF `EXIF` sub-chunk with even-byte padding and optional `"Exif\0\0"` prefix).
  - `strip_jpeg_metadata(jpeg)` lossless privacy sanitizer stripping EXIF/XMP (`APP1`), `APP12`, Photoshop/IPTC (`APP13`), and `COM` segments while preserving `SOI`, `APP0`, `APP2`, `APP14`, `DQT`, `DHT`, `DRI`, `SOF*`, `SOS` + entropy-coded pixel data, and `EOI` byte-for-byte.
  - `wrap_jpeg_exif_app1` helper for constructing valid JPEG `APP1` EXIF segments.
- **TIFF 6.0 / EXIF 2.32 IFD Engine (`tiff.blood`, `tags.blood`):**
  - Full `ByteOrder` (`LittleEndian` `"II"` & `BigEndian` `"MM"`) support and all 12 TIFF field types (`Byte`, `Ascii`, `Short`, `Long`, `Rational`, `SByte`, `Undefined`, `SShort`, `SLong`, `SRational`, `Float`, `Double`) with exact `Rational`/`SRational` and zero-denominator-safe `.to_f64()`.
  - Left-justified inline (`<= 4B`) vs indirect (`> 4B`) value layout in both `II` and `MM`.
  - Iterative, cycle-checked traversal of `Ifd0`, `Ifd1`, `ExifIfd`, `GpsIfd`, and `InteropIfd` with configurable `ParseLimits` (`max_ifds = 16`, `max_entries = 1024`, `max_value_bytes = 1 MiB`) and overflow/out-of-bounds rejection.
  - `encode_tiff_exif(exif, byte_order)` deterministic two-pass TIFF 6.0 / EXIF 2.32 writer in LE and BE with automatic sub-IFD offset computation and ascending tag ordering.
  - 130+ typed tag constants (`tags.blood`) covering IFD0, ExifIFD, all 32 GPS tags (`0x0000..=0x001F`), and InteropIFD, plus `parse_user_comment` / `decode_user_comment` (`ASCII`, `UNICODE` UTF-16LE/BE + BOM, `JIS`, `Undefined`).
- **GPS WGS84 & High-Level Camera Summary (`gps.blood`, `exif.blood`):**
  - `GpsInfo`, `dms_to_decimal`, `decimal_to_dms` (exact `1e-4`s tick arithmetic, rollover-free, `<= 1.4e-8°` error), `extract_gps`, and `append_gps_to_exif` supporting latitude/longitude bounds `[-90, 90]` / `[-180, 180]`, above/below sea level altitude (`GPSAltitudeRef`), UTC timestamps/datestamps, speed, and compass direction.
  - `Orientation` (`1..=8`) with `rotation_degrees()`, `is_mirrored()`, `swaps_dimensions()`, and `name()`.
  - `CameraSummary`, `ImageMetadata`, `parse_exif`, `summarize_camera`, `parse_metadata`, and RFC 8259 JSON serializer `to_json` via `std.json.Writer`.
- **IPTC IIM v4 Extractor & Writer (`iptc.blood`):**
  - Full IPTC IIM v4 parser (`parse_iptc`) supporting standard and extended (`0x8000`) dataset lengths, Record 2 editorial fields, repeatable `Keywords`, UTF-8 / ISO-8859-1 fallback, `encode_iptc`, and `wrap_jpeg_iptc_app13`.
- **Verification Suite:** 21 Blood tests across 4 containers, all 12 TIFF field types in LE/BE, inline vs indirect values, orientations 1..8, GPS coordinates/altitudes, `UserComment` encodings, IPTC standard/extended datasets, anti-DoS attacks, `@budget(max_heap_allocs: 0)` proofs, and `std.Tape` property/fuzz tests.
