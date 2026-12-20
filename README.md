# Leendexo

**Local full-text search for documents, archives, email, and source code.**  
Rust · Tantivy · SQLite · Axum · React · Tauri 2

[UI guide](docs/ui-guide.md) · [Settings](docs/settings.md) · [HTTP API](docs/api.md) · [Troubleshooting](docs/troubleshooting.md) · [Русский](README_rus.md) · [Latest build](#download) · [License](LICENSE)

![Leendexo — search demo](docs/assets/leendexo-demo.gif)

> This repository is a **release-only** repository. It contains the README files, release notes,
> and license notices; ready-to-use Windows builds are attached to each GitHub Release. Application
> source code and build output are not published here.

## Latest release — 2.8.0

| Download | Size |
|---|---:|
| [Leendexo-2.8.0-win64.zip](https://github.com/JeremyP42/Leendexo/releases/latest) — portable desktop + server | 128.7 MB |
| [Leendexo_2.8.0_x64-setup.exe](https://github.com/JeremyP42/Leendexo/releases/latest) — Windows installer | 81.9 MB |
| [SHA256SUMS.txt](https://github.com/JeremyP42/Leendexo/releases/latest) | checksums |

Builds are attached to the release as assets and are not stored in the repository. The full
documentation, screenshots, OCR runtime, licenses, and both launchers are included inside the
portable ZIP.

## Contents

- [Overview](#overview)
- [Features](#features)
- [Supported formats](#supported-formats)
- [Download](#download)
- [Run the portable package](#run-the-portable-package)
- [Requirements](#requirements)
- [Data and security](#data-and-security)
- [Documentation](#documentation)
- [Repository layout](#repository-layout)
- [License](#license)

## Overview

Leendexo indexes files directly on your computer and makes their contents searchable without
uploading anything to the cloud. A desktop application, a local web UI, and a headless server
share the same HTTP API and the same data directory.

The core extracts text from office documents, PDFs, e-books, source code, archives, ISO images,
and mailbox files; stores search data in Tantivy and SQLite; runs local OCR when needed; and
renders PDF, DOCX, EPUB, and HTML email in the preview pane.

- **Desktop** — native Tauri 2 window with tray integration.
- **Headless** — local Axum server with an authenticated browser UI.
- **Portable** — desktop, server, documentation, OCR runtime, and shared data layout in one ZIP.
- **Local-first** — loopback-only by default, token-protected API, no telemetry.

## Features

### Search

- Tantivy full-text search with Russian, English, and other stemmers.
- Phrases, uppercase `AND` / `OR` (`И` / `ИЛИ`), parentheses, exclusions, and fuzzy fallback.
- Query assistance: keyboard layout, transliteration, homoglyphs, and leet.
- Filters by folder, format, source, date, size, author, tags, language, plus numeric filters for
  matches, score, words, and pages.
- Snippets, highlighting, match counts, and duplicate detection by content hash.
- Independent scrolling for the results list; pagination and the result counter stay fixed at the
  bottom of the results pane.
- Search sessions, result presets, table column filters, and local query history.

### Indexing

- Create, edit, update, pause, resume, stop, optimize, and fully reindex indexes.
- Live CPU, system RAM, and GPU utilization in the indexing progress popup.
- Grouped index information: general settings, source data, index contents, indexing process,
  last-run stages, and on-disk structure.
- Source statistics show the total files/size in the indexed directories; index statistics show
  documents, regular files, documents extracted from archives/attachments, and index size.
- Local OCR with Tesseract; PDFium renders PDF pages. Optional PaddleOCR engine and language
  downloads for scanned PDFs, DjVu, and images. Word-level mixed-language OCR (enabled by default)
  runs each selected Tesseract language separately and merges words by coordinates and confidence.
- Image metadata extraction (EXIF camera, author, capture date, GPS) for PNG, JPEG, BMP, TIFF,
  WebP, and GIF.
- Open existing index directories and restore indexes after registry loss.
- Incremental updates, removal of deleted files, USN journal acceleration on Windows, and
  scheduled automatic updates.
- Per-index roots, exclusions, formats, encodings, analysis, limits, storage, and OCR settings.
- Background tasks with progress, pause/resume, cancellation, and error recovery.
- Error retry and per-file ignore rules.

### Preview and actions

- PDF.js canvas rendering with a selectable text layer.
- DOCX to HTML through mammoth.js, sanitized with DOMPurify; the HTML view uses the full modal
  width and contains wide tables without overflowing the page.
- EPUB rendering through epub.js in a sandboxed iframe.
- Sanitized HTML email with remote images disabled.
- Expand/collapse button in the modal preview, always placed to the left of **Open**. Expanded
  text mode uses the available width; original PDF/DOCX/EPUB views keep their natural layout.
- Large documents show a window of content around the current match instead of creating millions
  of DOM rows.
- Open, reveal, open folder, copy path, download, and properties actions.

### Desktop and server

- Embedded Axum server inside the Tauri process.
- Single-instance activation; closing the window exits or hides to the tray, depending on the
  `close_action` setting.
- Ephemeral local port by default, explicit port when needed.
- API token stored in `<data>/.api-token`, plus editable additional tokens with three access
  levels and per-index access:
  - `read` — use allowed indexes: search and read documents;
  - `editor` — also configure allowed indexes and start updates, but not create or delete them;
  - `admin` — server settings, logs, extractors, file system, data directory, and token management.
- Configurable network access: localhost, LAN, or a custom `IP/mask` allowlist.
- Shared desktop/headless data directory with an exclusive lock.
- SSE events for indexing progress and journal updates.
- Russian and English interface, dark, light, and corporate themes.

## Supported formats

| Group | Formats |
|---|---|
| Documents | PDF, DOC, DOCX, XLS, XLSX, XLSM, PPT, PPTX, MPP, ODT, ODS, ODP, ODG, OTT, OTS, OTP, OTG, RTF, VSD, VSDX, DjVu, EPUB |
| Text and data | TXT, MD, MDX, CSV, TSV, LOG, NFO, SRT, VTT, SUB, JSON, JSONL, XML, YAML, TOML, INI, CFG, CONF, PROPERTIES, ENV |
| Web and email | HTML, HTM, MHT, MHTML, MBOX, EML, PST |
| Source code | C/C++, Rust, JavaScript/TypeScript/React, Java/Kotlin, Go, Python, C#/F#, PHP, Ruby, SQL, Swift, Dart, Lua, Scala, Elixir, Erlang, Haskell, shell, PowerShell, Terraform, Nix, and more |
| Images | PNG, JPG, JPEG, JFIF, BMP, TIF, TIFF, WebP, GIF |
| Archives and disk images | ZIP, JAR, 7Z, RAR, TAR, TAR.GZ, TGZ, GZ, ISO |

VSD text is extracted from legacy OLE streams without layout. DjVu uses its text layer when
present and falls back to OCR for scans. ISO supports ISO 9660/Joliet; UDF-only images are not
supported. Office files are detected by package contents, so renamed Visio or MHTML files are
routed correctly.

## Download

Download the latest files from the table at the top of this page or from the
[Releases](https://github.com/JeremyP42/Leendexo/releases) page. Every release contains:

```text
Leendexo-<version>-win64.zip
Leendexo_<version>_x64-setup.exe
SHA256SUMS.txt
```

The portable archive contains:

```text
Leendexo.exe
LeendexoServer.exe
start-desktop.bat
start-server.bat
start-server-nobrowser.bat
frontend\dist\
data\
extractors\user\
OCR\
licenses\
docs\
README.md
README_rus.md
LICENSE
THIRD_PARTY_LICENSES.md
release.json
SHA256SUMS.txt
```

## Run the portable package

Unpack the ZIP and run:

```bat
start-desktop.bat
```

Starts the native desktop application.

```bat
start-server.bat
```

Starts the headless server, prints an authenticated URL, and opens the browser. Use
`start-server-nobrowser.bat` to keep the browser closed.

Desktop and server share `data\` by default, so they cannot run at the same time because of the
data lock. Use `--data-dir PATH` for a separate server profile.

Close a previous Leendexo instance completely, including the tray icon, before launching a new
build. Single-instance mode activates the already running copy instead of starting a second one.

## Requirements

- Windows 10 or 11, 64-bit;
- Microsoft Edge WebView2 Runtime for desktop mode;
- 4 GB RAM minimum; 8 GB or more recommended for large indexes;
- free disk space for the indexes and OCR runtime (the portable package is about 129 MB).

Linux and macOS Tauri builds are supported by the source project, but this release repository
publishes the Windows package.

## Data and security

Default data location:

- portable build — `data/` next to `Leendexo.exe`;
- installed Windows — `%LOCALAPPDATA%\Leendexo`.

The server binds to `127.0.0.1` by default and chooses an ephemeral port. Network access requires
an explicit LAN or custom-network setting. Every API route except `/api/health` requires a token
from `<data>/.api-token`, sent as `X-Leendexo-Token` or `?token=`. Additional tokens are stored as
BLAKE3 hashes only and can be limited to selected indexes.

The full portable package includes `docs/security.md` and `docs/security_rus.md`.

## Documentation

The user-facing guides are published in this repository:

- [UI guide](docs/ui-guide.md) — every screen, the preview pane, and the keyboard workflow;
- [Settings reference](docs/settings.md) — all global and per-index options;
- [HTTP API](docs/api.md) — routes, tokens, and SSE events;
- [Troubleshooting](docs/troubleshooting.md) — common errors and how to fix them.

Full bilingual documentation is also included in the portable ZIP under `docs/`:

| Document | English | Русский |
|---|---|---|
| Architecture | `docs/architecture.md` | `docs/architecture_rus.md` |
| UI guide | [docs/ui-guide.md](docs/ui-guide.md) | [docs/ui-guide_rus.md](docs/ui-guide_rus.md) |
| HTTP API | [docs/api.md](docs/api.md) | [docs/api_rus.md](docs/api_rus.md) |
| Build and deployment | `docs/deployment.md` | `docs/deployment_rus.md` |
| Security | `docs/security.md` | `docs/security_rus.md` |
| Settings reference | [docs/settings.md](docs/settings.md) | [docs/settings_rus.md](docs/settings_rus.md) |
| Data layout | `docs/data-layout.md` | `docs/data-layout_rus.md` |
| Extractor protocol | `docs/extractor-protocol.md` | `docs/extractor-protocol_rus.md` |
| Troubleshooting | [docs/troubleshooting.md](docs/troubleshooting.md) | [docs/troubleshooting_rus.md](docs/troubleshooting_rus.md) |

Links without markup ship inside the portable package only.

The packaged API reference also includes `/api/system/usage` for CPU/RAM/GPU utilization and
`/api/indexes/{id}/source-stats` for source-directory statistics.

## Repository layout

```text
README.md, README_rus.md   release notes and quick start
docs/                      UI guide, settings, HTTP API, troubleshooting, screenshots
docs/assets/               demo GIF used at the top of both READMEs
LICENSE                    project license
THIRD_PARTY_LICENSES.md    third-party notices
```

Build output (`build/`) is ignored by Git: the portable ZIP, the installer, and `SHA256SUMS.txt`
are uploaded as release assets instead.

Source code, build scripts, tests, caches, and local data are intentionally excluded from this
release repository.

## License

The Leendexo source is MIT — see [LICENSE](LICENSE). Prebuilt packages also include third-party
components under their own licenses; see [THIRD_PARTY_LICENSES.md](THIRD_PARTY_LICENSES.md),
including the UnRAR condition for RAR support.
