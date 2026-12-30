# Third-Party Notices and Specification References

`exif_tiff` (`github:Blood-Libs/exif-tiff`) is an independent, clean-room implementation written in pure Blood `v0.0.26` (`caps: []`, zero `unsafe`, zero OS/disk I/O, zero external dependencies, compatible with native LLVM targets, the Blood BIR VM, and freestanding `wasm32-unknown-unknown`).

## Open Specifications Implemented

### 1. JEITA CP-3451C — Exchangeable Image File Format for Digital Still Cameras: Exif Version 2.32
- **Reference:** CIPA DC-008-Translation-2019 / JEITA CP-3451C (Exif 2.32, May 2019)
- **Scope:** EXIF TIFF header inside JPEG `APP1` (`0xFFE1`, `"Exif\0\0"`), IFD0 / IFD1 / ExifIFD (`0x8769`) / GPSIFD (`0x8825`) / InteroperabilityIFD (`0xA005`) traversal, 130+ canonical tag constants and names including all 32 GPS tags (`0x0000..=0x001F`), `Orientation` (`1..=8`), `UserComment` (`0x9286`) character-code prefix decoding (`ASCII\0\0\0`, `UNICODE\0`, `JIS\0\0\0\0\0`, undefined), WGS84 GPS DMS ↔ decimal conversion with `GPSAltitudeRef`, and `CameraSummary` extraction.

### 2. TIFF Revision 6.0 Specification
- **Reference:** Adobe Developers Association, *TIFF Revision 6.0*, June 3, 1992
- **Scope:** Little-Endian (`"II"`, `0x4949`) and Big-Endian (`"MM"`, `0x4D4D`) byte orders, magic `42` (`0x002A`), all 12 baseline and extended TIFF field types (`BYTE`, `ASCII`, `SHORT`, `LONG`, `RATIONAL`, `SBYTE`, `UNDEFINED`, `SSHORT`, `SLONG`, `SRATIONAL`, `FLOAT`, `DOUBLE`), left-justified inline (`<= 4B`) vs indirect (`> 4B`) value layout, ascending tag-order IFD writer, and anti-DoS cycle/bounds/overflow guards.

### 3. ITU-T T.81 (JPEG) & Adobe Photoshop File Formats (APP13 / 8BIM)
- **Reference:** ITU-T Recommendation T.81 / ISO/IEC 10918-1 (JPEG); Adobe Photoshop File Formats Specification (Image Resource Blocks `8BIM`)
- **Scope:** Marker stream traversal with `0xFF` fill-byte handling, stopping cleanly at `SOS` (`0xFFDA`) / `EOI` (`0xFFD9`) without scanning entropy-coded pixel data, `APP1` EXIF vs XMP (`"http://ns.adobe.com/xap/1.0/\0"`) disambiguation, `APP13` (`0xFFED`, `"Photoshop 3.0\0"`) `8BIM` Image Resource block parsing with even-byte Pascal string and payload padding for resource ID `0x0404` (IPTC-NAA), and lossless `strip_jpeg_metadata` privacy sanitization.

### 4. PNG Extensions 1.5 — `eXIf` Chunk
- **Reference:** PNG Development Group, *Extensions to the PNG 1.2 Specification, Version 1.5.0* — `eXIf` chunk specification (2017)
- **Scope:** 8-byte PNG signature validation (`\x89PNG\r\n\x1A\n`) and O(1) length-based chunk skipping to locate the raw TIFF/EXIF `eXIf` chunk without decoding `IDAT` pixel streams.

### 5. Google WebP Container Specification (RIFF)
- **Reference:** Google WebP Container Specification (<https://developers.google.com/speed/webp/docs/riff_container>)
- **Scope:** `RIFF....WEBP` header validation, even-byte padded sub-chunk traversal for `EXIF` (including optional leading `"Exif\0\0"` prefix) and `XMP ` chunks without decoding VP8/VP8L bitstreams.

### 6. IPTC Information Interchange Model (IIM) Version 4
- **Reference:** International Press Telecommunications Council (IPTC), *Information Interchange Model Version 4* (IIM v4.1 / v4.2)
- **Scope:** Standard DataSet tags (`0x1C <record> <dataset> <len16> <data>`) and Extended DataSet tags (bit `0x8000` with 1..4-byte big-endian length prefix), Application Record (Record 2) editorial fields (`ObjectName`, repeatable `Keywords`, `DateCreated`, `TimeCreated`, `Byline`, `BylineTitle`, `City`, `ProvinceState`, `CountryCode`, `Country`, `Headline`, `Credit`, `Source`, `CopyrightNotice`, `CaptionAbstract`, `WriterEditor`), UTF-8 with ISO-8859-1 fallback decoding, and binary encoding.

## Trademarks

Exif is a trademark of JEITA/CIPA. TIFF and Photoshop are trademarks or registered trademarks of Adobe Inc. WebP is a trademark of Google LLC. IPTC is a trademark of the International Press Telecommunications Council. This project is an independent clean-room implementation and is not affiliated with or endorsed by any of those organizations.
