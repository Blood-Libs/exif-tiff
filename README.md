# `exif_tiff`

<!-- blood-libs:header:start -->
<p align="left"><a href="https://github.com/Blood-Libs/exif-tiff/actions/workflows/ci.yml"><img src="https://github.com/Blood-Libs/exif-tiff/actions/workflows/ci.yml/badge.svg" alt="CI"></a> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/blood-v0026.svg" alt="Blood v0.0.26"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/caps-empty.svg" alt="caps: []"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/unsafe-zero.svg" alt="0 unsafe"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/wasm-freestanding.svg" alt="wasm32 0 imports"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/license-mit.svg" alt="MIT"> <a href="https://nerdofertas.com/"><img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/sponsor-nerd-ofertas.svg" alt="sponsor: Nerd Ofertas"></a></p>

> **Install (`Blood v0.0.26`):** `blood pkg add github:Blood-Libs/exif-tiff@v0.1.0 --name exif_tiff`
> **Docs & Benchmarks:** [blood-libs.github.io/exif-tiff/](https://blood-libs.github.io/exif-tiff/) · **Catalog:** [Blood-Libs Catalog](https://github.com/Blood-Libs/.github/blob/main/CATALOG.md) · **All 340 benchmarks:** [Blood-Libs/benchmarks](https://github.com/Blood-Libs/benchmarks) · **Category:** Media, Audio & Layout

| Target | Blood `v0.0.26` | Rust `1.101` | Delta |
|---|---:|---:|---|
| Native x86_64 | 0.107 ms | 0.283 ms | **Blood 2.65× faster** |
| WASM32 `Oz` gz | 11.5 KiB | 29.0 KiB | -60% |
| Native ELF / RSS | 161.0 KiB / 1664 KiB | 354.1 KiB / 2256 KiB | -55% ELF |
| LLVM Tests | 21/21 passed (0.83s) | N/A | `0 failed` |
<!-- blood-libs:header:end -->

Pure Blood `v0.0.26` zero-decode **EXIF 2.32 (JEITA CP-3451C)**, **TIFF 6.0 (`II`/`MM`)**, **GPS WGS84**, and **IPTC IIM v4** metadata extractor, binary EXIF/IPTC serializer, RFC 8259 JSON exporter, and lossless JPEG privacy sanitizer across **JPEG**, **TIFF**, **PNG (`eXIf`)**, and **WebP (`EXIF`)** containers.

- **Zero-decode metadata extraction** — operates 100% over `[u8]` in memory without decoding image pixels, stopping at JPEG `SOS` and O(1)-skipping PNG/WebP chunks.
- **Zero capabilities (`caps: []`)**, **0 `unsafe`**, **0 external dependencies** (Blood `std` only), compatible with native LLVM targets, the Blood BIR VM, and freestanding `wasm32-unknown-unknown`.
- **Zero-allocation container probing** — `detect_container`, `find_exif_payload_span`, `find_iptc_payload_span`, `find_iptc_in_app13_payload`, and `find_xmp_payload_span` are proven under **`@budget(max_heap_allocs: 0)`** across all 4 containers.
- **Anti-DoS hardened** — iterative cycle-checked IFD traversal (`IfdCycleDetected`), configurable `ParseLimits` (`max_ifds = 16`, `max_entries = 1024`, `max_value_bytes = 1 MiB`), overflow-checked chunk/count sizing, and zero-denominator-safe `Rational`/`SRational`.

## Installation

```sh
blood pkg add github:Blood-Libs/exif-tiff@v0.1.0
```

## Quick Examples

### Extract EXIF, Camera Summary, GPS & IPTC from JPEG / TIFF / PNG / WebP

```blood
// Zero-allocation container detection & EXIF span probing
let container: exif_tiff.ImageContainer = exif_tiff.detect_container(image_bytes)
let exif_span: exif_tiff.Span = exif_tiff.find_exif_payload_span(image_bytes)?

// Unified extraction across JPEG, TIFF (II/MM), PNG (eXIf), and WebP (EXIF)
let meta: exif_tiff.ImageMetadata = exif_tiff.parse_metadata(image_bytes)?
if meta.summary is .Some(cam) {
    // Camera make/model, lens, exposure, orientation, and WGS84 GPS
    let _make: Option<str> = cam.make
    let _iso: Option<u32> = cam.iso
    if cam.orientation is .Some(orient) {
        let _deg: u16 = orient.rotation_degrees()
        let _flip: bool = orient.is_mirrored()
    }
    if cam.gps is .Some(gps) {
        let _lat: f64 = gps.latitude   // [-90.0, 90.0]
        let _lon: f64 = gps.longitude  // [-180.0, 180.0]
        let _alt: Option<f64> = gps.altitude_m
    }
}

// Export full metadata (summary, GPS, all IFD entries, IPTC) as RFC 8259 JSON
let json_str: str = exif_tiff.to_json(meta)
```

### Build & Encode EXIF Blocks (Little-Endian `II` or Big-Endian `MM`)

```blood
let ex: exif_tiff.TiffExif = exif_tiff.TiffExif.new(.LittleEndian)
ex.push(.Ifd0, exif_tiff.TAG_MAKE, .Ascii(["Fujifilm"]))
ex.push(.Ifd0, exif_tiff.TAG_MODEL, .Ascii(["X-T5"]))
ex.push(.Ifd0, exif_tiff.TAG_ORIENTATION, .Short([6u16]))
ex.push(.ExifIfd, exif_tiff.TAG_EXPOSURE_TIME, .Rational([exif_tiff.Rational.new(1u32, 500u32)]))
ex.push(.ExifIfd, exif_tiff.TAG_ISO_SPEED_RATINGS, .Short([400u16]))

let sp_gps: exif_tiff.GpsInfo = exif_tiff.GpsInfo {
    latitude: -23.5505,
    longitude: -46.6333,
    altitude_m: .Some(760.0),
    timestamp_utc: .Some("17:22:10"),
    datestamp: .Some("2026:12:30"),
    speed: .None,
    speed_ref: .None,
    img_direction: .None,
    img_direction_ref: .None,
}
exif_tiff.append_gps_to_exif(sp_gps, mut ex)?

let tiff_le: Vec<u8> = exif_tiff.encode_tiff_exif(ex, .LittleEndian)?
let tiff_be: Vec<u8> = exif_tiff.encode_tiff_exif(ex, .BigEndian)?
let app1_segment: Vec<u8> = exif_tiff.wrap_jpeg_exif_app1(tiff_le.view_of())?
```

### Lossless JPEG Privacy Sanitizer (No Re-Encoding)

```blood
// Strips APP1 (EXIF & XMP), APP12, APP13 (Photoshop / IPTC), and COM segments
// while preserving SOI, APP0 (JFIF), APP2 (ICC), APP14 (Adobe), DQT, DHT, DRI,
// SOF*, SOS + entropy-coded pixel data, and EOI byte-for-byte.
let sanitized: Vec<u8> = exif_tiff.strip_jpeg_metadata(raw_jpeg)?
```

## API Surface

| Module | Key Types & Functions |
|---|---|
| `container.blood` | `ImageContainer`, `Span` (`.len`, `.is_empty`, `.slice`), `detect_container` *(0-alloc)*, `find_exif_payload_span` *(0-alloc)*, `find_iptc_payload_span` *(0-alloc)*, `find_iptc_in_app13_payload` *(0-alloc)*, `find_xmp_payload_span` *(0-alloc)*, `strip_jpeg_metadata`, `wrap_jpeg_exif_app1` |
| `tiff.blood` | `ByteOrder`, `IfdId`, `FieldType` (all 12 TIFF 6.0 types), `Rational`, `SRational`, `FieldValue`, `IfdEntry`, `ParseLimits`, `TiffExif`, `parse_tiff`, `parse_tiff_with_limits`, `encode_tiff_exif` |
| `tags.blood` | 130+ typed `TAG_*` constants (IFD0, ExifIFD, all 32 GPS tags `0x0000..=0x001F`, InteropIFD), `tag_name`, `tag_display_name`, `format_hex_u16`, `UserCommentEncoding`, `UserComment`, `parse_user_comment`, `decode_user_comment` |
| `gps.blood` | `GpsInfo`, `dms_to_decimal`, `decimal_to_dms`, `extract_gps`, `append_gps_to_exif` |
| `iptc.blood` | `IptcDataset`, `IptcMetadata`, `IPTC_DS_*` constants, `parse_iptc`, `push_iptc_dataset`, `encode_iptc`, `wrap_jpeg_iptc_app13` |
| `exif.blood` | `Orientation` (`1..=8`, `.rotation_degrees`, `.is_mirrored`, `.swaps_dimensions`), `CameraSummary`, `ImageMetadata`, `parse_exif`, `summarize_camera`, `parse_metadata`, `to_json` |
| `error.blood` | `ExifError` (`@derive(Copy, Eq, Show)` with `.format()`) |

## Specification Coverage

| Specification | Coverage | Verification |
|---|---|---|
| **TIFF 6.0** (Little-Endian `II` & Big-Endian `MM`) | **Full baseline + extended field types (1..12)** — inline (`<= 4B`, left-justified) vs indirect (`> 4B`), IFD0/IFD1/ExifIFD/GPSIFD/InteropIFD traversal, ascending tag-order writer, cycle/overflow/bounds anti-DoS | Unit tests for all 12 types in LE & BE + inline padding + cycle/OOB/overflow tests + `std.Tape` roundtrip & fuzz |
| **JEITA CP-3451C (Exif 2.32)** | **130+ tag dictionary**, `Orientation 1..8`, `CameraSummary`, `UserComment` (`ASCII`/`UNICODE` UTF-16LE & UTF-16BE + BOM/`JIS`/undefined), GPS WGS84 DMS ↔ decimal (`<= 1.4e-8°`) with altitude above/below sea level | São Paulo / Tokyo / Dead Sea / poles / carry-rollover tests + `std.Tape` GPS roundtrip |
| **JPEG (ITU-T T.81)** | `APP1` EXIF (`"Exif\0\0"`), skips XMP `APP1`, stops at `SOS`/`EOI` without scanning compressed data; `APP13` Photoshop 3.0 `8BIM` `0x0404` IPTC; lossless `strip_jpeg_metadata` | Synthetic JPEG tests with fill bytes, XMP-before-EXIF, fake EXIF after `SOS`, byte-exact sanitizer proof + `@budget(max_heap_allocs: 0)` |
| **PNG Extensions 1.5 (`eXIf`)** | 8-byte signature check + O(1) length-based chunk skip to `eXIf`, overflow/truncation guards | Synthetic PNG tests + chunk overflow rejection + `@budget(max_heap_allocs: 0)` |
| **WebP RIFF (`EXIF` / `XMP `)** | `RIFF....WEBP` header + even-byte padded sub-chunk walker + optional `"Exif\0\0"` prefix stripping | Plain & `"Exif\0\0"`-prefixed WebP + odd-chunk padding tests + `@budget(max_heap_allocs: 0)` |
| **IPTC IIM v4** | Standard & Extended (`0x8000`) dataset tags, Record 2 editorial fields + repeatable `Keywords`, UTF-8 / ISO-8859-1 fallback, encoder & `APP13` wrapper | Full Record 2, >32 KiB extended dataset, multi-`8BIM` Pascal padding, and `std.Tape` roundtrip & fuzz |

## Known Limitations / Phase 2 Scope

- **Vendor MakerNotes (`0x927C`):** exposed verbatim as `FieldValue.Undefined` bytes; camera-vendor-specific MakerNote sub-IFD decoding (Canon/Nikon/Sony/Fujifilm proprietary tables) is intentionally out of scope for v0.1.0.
- **BigTIFF (`0x002B`, 64-bit offsets) & HEIF/AVIF (`ISOBMFF` `Exif` box):** currently outside v0.1.0 scope; `detect_container` returns `.Unknown` and `parse_tiff` rejects magic != `42` with `InvalidTiffMagic`.
- **Multi-segment JPEG APP13 IPTC (> 64 KiB split across multiple APP13 markers):** `find_iptc_payload_span` extracts single-segment APP13 blocks with 0 heap allocations.
- **XMP XML parsing:** `find_xmp_payload_span` locates raw XMP XML spans in JPEG and WebP with 0 heap allocations; full RDF/XML property parsing is left to callers.

<!-- blood-libs:benchmarks:start -->
## Benchmarks (Blood `v0.0.26` / pkg `v0.1.0` vs Rust `1.101`)

Measured on Linux x86_64 (AMD Ryzen 9 9950X3D, Ubuntu 24.04 Docker, Clang 18.1.3, LLD/`wasm-ld` 18.1.3, `rustc 1.101.0`, Node.js v22.24.0 V8, `wasm-opt` 108, `gzip -9 -n`) against `kamadak-exif` 0.6.2 using identical fixtures, identical FNV-1a 64-bit output checksums (`11620525812250850296`), ABBA interleaving, and `5×` liveness gates. Full harness and all 340 libraries: [`Blood-Libs/benchmarks`](https://github.com/Blood-Libs/benchmarks).

**Workload:** 93-exif-tiff Benchmark Workload (EXIF 2.32 & TIFF 6.0 Metadata Extraction Across JPEG APP1 and Raw TIFF)

| Metric | Blood `v0.0.26` (`0 unsafe`) | Rust `1.101` (`lto=fat`) | Comparison |
|---|---:|---:|---|
| **Native x86_64 speed** (median, 15 ABBA) | 0.107 ms/call | 0.283 ms/call | **Blood 2.65× faster** |
| **Native Peak RSS** (`/usr/bin/time -v`) | 1664 KiB | 2256 KiB | -26% |
| **Native ELF binary** (stripped release) | 161.0 KiB | 354.1 KiB | -55% |
| **Release build time** (cold) | 1.5s | 4.5s | 3.0× faster Blood build |
| **WASM32 speed** (Node V8, 0 host imports) | 0.280 ms/call | 0.385 ms/call | **Blood 1.37× faster** |
| **WASM32 `speed` size** (raw / `gzip -9 -n`) | 31.9 KiB / **12.3 KiB** | 81.7 KiB / 30.5 KiB | -60% gzip |
| **WASM32 `size + wasm-opt -Oz`** (raw / gz) | 24.8 KiB / **11.5 KiB** | 68.4 KiB / 29.0 KiB | -60% gzip |
| **Native LLVM test suite** (`--engine native`) | `ok listed=0 picked=21 executed=21 passed=21 failed=0 skipped=0 refused=0` (0.83s) | — | 0 failed, 0 refused |

> **Honest note:** **Blood is 2.65× faster natively** (`0.107 ms` vs `0.283 ms`) and **Blood is 1.37× faster in WASM32** (-60% `Oz` gz), with `0 unsafe`, `caps: []`, -55% native ELF, and -26% Peak RSS.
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

## License

MIT License — see [LICENSE](LICENSE) and [NOTICE.md](NOTICE.md).
