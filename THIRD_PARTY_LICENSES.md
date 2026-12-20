# Third-party licenses

## License scope

The Leendexo source code is released under the MIT License; see [LICENSE](LICENSE). Prebuilt
packages aggregate third-party components that remain under their own licenses. The MIT license
does not replace or relicense those components.

## Rust dependencies

`Cargo.lock` pins about 550 crates. The declared licenses are MIT, Apache-2.0, BSD-2-Clause,
BSD-3-Clause, ISC, Zlib, Unicode-3.0, CC0-1.0, Unlicense, BSL-1.0, or compatible dual/triple
options. No GPL-only or AGPL-only Rust dependency is used.

- Apache-2.0 components require keeping their license text and any `NOTICE` file.
- Dual-licensed components (for example `MIT OR Apache-2.0`) may be used under either option.
- Linux desktop builds link the system WebKitGTK/GTK stack dynamically; it is not bundled in the
  Windows package.
- Windows GNU builds link the Rust self-contained MinGW runtime with `rust-lld`; the
  application does not ship `libstdc++-6.dll`, `libgcc_s_seh-1.dll`, or
  `libwinpthread-1.dll`. The third-party Tesseract bundle in `OCR/windows-x64` has its own
  copies of the GCC runtime; their texts are in `licenses/` and `OCR/licenses/`.

## Frontend dependencies

React, React DOM, `pdfjs-dist`, `mammoth`, `epub.js`, `DOMPurify`, Vite, and the remaining
runtime packages are MIT, ISC, BSD, or Apache-2.0 licensed. `DOMPurify` is
`MPL-2.0 OR Apache-2.0`; this project uses the Apache-2.0 option. `jszip` is
`MIT OR GPL-3.0-or-later`; this project uses the MIT option. `caniuse-lite` is CC-BY-4.0 and is
a build-time dependency (attribution is required if its data is redistributed).

## OCR runtime (`OCR/`)

The Windows OCR bundle is a Tesseract build with its runtime DLLs:

| Component | License |
|---|---|
| Tesseract 5.5.3 | Apache-2.0 (`OCR/licenses/tesseract.txt`) |
| Leptonica | BSD-2-Clause |
| PDFium | BSD-3-Clause plus third-party notices (`OCR/licenses/pdfium.txt`, `icu.txt`, `libjpeg_turbo.*`, `libpng.txt`, `libopenjpeg.txt`, `zlib.txt`, and others) |
| `tessdata` models (`rus`, `eng`, `osd`) | Apache-2.0 |
| MSYS2 runtime DLLs in `OCR/windows-x64` | Mixed: permissive licenses, LGPL, and GCC Runtime Library Exception |

The bundle contains only the 33 DLLs in the Tesseract import closure; unused GTK/Cairo/Pango/ICU
DLLs were removed. A per-DLL inventory is in `OCR/licenses/README.md`.

Two points need attention when redistributing the OCR folder:

- `libjbig-0.dll` is JBIG-KIT, licensed **GPL-2.0**, and is linked through `libtiff`.
  Redistributing it requires the GPL-2.0 text and the corresponding source (or a written offer),
  or a Tesseract/libtiff build without JBIG support.
- The set also includes LGPL runtime libraries (for example `libiconv`, `libintl`, `libidn2`,
  `libunistring`) and GCC runtime libraries under GPLv3 with the GCC Runtime Library Exception.
  They are dynamically linked; their license texts and, where required, source availability must
  accompany the binary. The texts, a written source offer, and upstream source links are in
  `OCR/licenses/` and `licenses/SOURCE-OFFER.md`.

## PaddleOCR / ONNX Runtime

PaddleOCR support uses `paddle-ocr-rs` (Apache-2.0) and ONNX Runtime 1.22 (MIT). The bundled
PP-OCRv5 mobile detector, PP-OCRv5 Cyrillic recognition model, and PP-OCRv1 text-line classifier
are published by the PaddleOCR project (Apache-2.0) and converted to ONNX by the
RapidOCR/PaddlePaddle projects (Apache-2.0). Model sources:

- `https://huggingface.co/PaddlePaddle/PP-OCRv5_mobile_det_onnx`
- `https://huggingface.co/PaddlePaddle/cyrillic_PP-OCRv5_mobile_rec_onnx`
- `https://huggingface.co/SWHL/RapidOCR`

See `OCR/paddle/README.txt` for details.

## unrar-rs

RAR support uses `unrar-rs`, licensed under Apache-2.0 with the following condition on its RAR
engine:

> UnRAR source code may be used in any software to handle
> RAR archives without limitations free of charge, but cannot be
> used to develop RAR (WinRAR) compatible archiver and to
> re-create RAR compression algorithm, which is proprietary.
> Distribution of modified UnRAR source code in separate form
> or as a part of other software is permitted, provided that
> full text of this paragraph, starting from "UnRAR source code"
> words, is included in license, or in documentation if license
> is not available, and in source code comments of resulting package.

A binary distribution of Leendexo must include the `unrar-rs` license file with this paragraph.

## Other notable components

- `office_oxide` — MIT OR Apache-2.0 (DOC/DOCX, XLS/XLSX, PPT/PPTX readers).
- `outlook-pst` — MIT (Outlook PST reader); test fixture generation uses the MIT-licensed
  `outlook-pst-rw` fork.
- `djvu-rs` — MIT (DjVu text layer; no GPL dependencies).
- `iso9660` — MIT OR Apache-2.0 (ISO 9660 images).
- `pdf-extract` / `lopdf` — MIT.
- Tantivy, Axum, Tauri, SQLite bindings and the remaining crates retain their own licenses as
  declared in their crate metadata.

This notice is informational and does not replace the license texts shipped by the respective
components.

## Binary distribution checklist

1. Include `LICENSE`, `THIRD_PARTY_LICENSES.md`, and `licenses/` in the package.
2. Keep the full `unrar-rs` license text with the UnRAR paragraph (`licenses/unrar-rs-LICENSE.txt`).
3. Ship an Apache-2.0 text and any required `NOTICE` attribution.
4. Keep `OCR/licenses/README.md` in sync with every DLL in `OCR/windows-x64`; keep the LGPL,
   GPL-2.0, and GCC runtime exception texts plus the source links.
5. Either keep `libjbig` with full GPL-2.0 compliance or rebuild without JBIG support.
6. Do not describe the whole binary package as "MIT only"; the MIT license applies to the
   Leendexo source, while bundled components keep their own licenses.
