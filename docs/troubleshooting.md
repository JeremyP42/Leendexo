# Troubleshooting

[Русская версия](troubleshooting_rus.md)

## 401 Unauthorized

- Open the authenticated URL printed in the console:
  `Authenticated UI: http://.../?token=...`.
- In the desktop application the token is passed automatically.
- For API requests add `X-Leendexo-Token: <token>`.
- The token is stored in `<data>/.api-token` and is regenerated on every start.
- Additional `read`/`editor`/`admin` tokens are managed in **Settings → Server**. A `read`
  token cannot call `/api/tokens`, `/api/logs`, or `/api/fs`; an `editor` token can configure
  and update its allowed indexes but cannot create or delete them.
- For development you can pass `VITE_LEENDEXO_TOKEN`.

## Port is busy

- A free port (`0`) is used by default.
- Headless with `--port 8420` fails if the port is busy.
- Desktop picks a free port if the preferred one is busy.
- Check listeners: `Get-NetTCPConnection -State Listen | Where LocalPort -eq 8420`.

## "Data directory is already used by another instance"

- A desktop or headless instance is already running on the same `<data>`.
- Close the other instance.
- A second desktop launch should activate the existing window through
  `tauri-plugin-single-instance`.
- Make sure no `LeendexoServer.exe` process is left behind.

## WebView2 not found (Windows)

Install Microsoft Edge WebView2 Runtime:

```text
https://developer.microsoft.com/microsoft-edge/webview2/
```

Windows 10/11 usually includes it.

## Empty desktop window

- Rebuild the frontend and the application:
  ```bash
  npm --prefix frontend run build
  build-release.bat
  ```
- Check `GET http://127.0.0.1:<port>/api/health`.
- In a development build, open the Tauri DevTools and inspect CSP/console errors.

## PDF is not displayed

- PDF.js works through the `pdfjs-dist` worker.
- CSP must contain `worker-src 'self' blob:`.
- Check that the PDF is valid and reachable by `doc_id`.
- PDF inside archives is shown as text; the original bytes are not extracted.

## DOCX preview is empty

- Switch to **Original** or **Text** — HTML mode depends on mammoth.js.
- If the document is damaged, the text view opens instead.
- Rebuild the frontend (`npm --prefix frontend run build`).

## HTML email is empty

- The HTML body is stored during indexing; reindex the mailbox.
- Scripts and remote images are blocked by DOMPurify — this is expected.
- Older indexes may not contain HTML; the text view is shown instead.

## Preview says the file is too large

`ui.preview_max_mb` (20 MB by default) limits only the text preview. Increase it in settings or
use **Open** / **Download** for the full document.

## A large document shows only a fragment

This is expected for very large documents: the preview shows a window around the current match
instead of the whole text. This prevents the UI from creating millions of DOM rows and consuming
gigabytes of memory. Use **Open** or **Download** for the full document.

## The application uses a lot of memory

- Large previews are windowed; if memory still grows, update to 2.7.55 or newer.
- The **Maximum speed** preset in **Settings → Resources & cache** allows the Tantivy writer to
  use up to 4 GB. On smaller machines choose **Balanced** or **Background**.
- Tantivy and SQLite use memory-mapped files, so part of the reported memory can be file cache
  that Windows reclaims under pressure.
- Close the previous Leendexo instance, including the tray icon, before launching a new build.

## GPU shows “n/a”

- Windows GPU Engine counters are used first; some systems have them disabled.
- NVIDIA has an NVML fallback (`nvml.dll`). Without a supported driver or GPU the value remains
  “n/a”.
- CPU and RAM continue to work independently.

## OCR is not applied

- Check **Settings → Indexing → OCR** and the index's own OCR settings in custom mode.
- Make sure the format is in the OCR format list (PDF, DjVu, PNG, JPEG, JFIF, BMP, TIFF, WebP,
  GIF).
- Images smaller than the minimum resolution or file size are skipped.
- Language models are downloaded separately; check **Settings → Indexing → OCR → Languages**.
- PaddleOCR requires the models and ONNX runtime in `OCR/paddle`.

## Windows build fails (GNU toolchain)

- **`cargo` uses MSVC even though MinGW is installed** — `rust-toolchain.toml` pins the stable
  channel, which resolves to the MSVC host by default. Set the toolchain explicitly:
  `$env:RUSTUP_TOOLCHAIN = "stable-x86_64-pc-windows-gnu"`. The release script does this when
  `gcc` is in `PATH` and `cl.exe` is not.
- **`gcc` not found while compiling `rusqlite`** — add the MinGW-w64 `bin` directory (w64devkit
  or MSYS2) to `PATH` and reopen the terminal. `scripts/build-release.ps1` checks for `gcc`
  and stops with a clear message.
- **`cannot find dllcrt2.o`** — the external w64devkit/MinGW installation is incomplete. Keep
  the checked-in `.cargo/config.toml` (`linker = "rust-lld"`,
  `rustflags = ["-C", "link-self-contained=yes"]`) and do not pass `-C linker=gcc`.
- **`libstdc++-6.dll` / `libgcc_s_seh-1.dll` missing when starting the app** — do not copy
  those files into the package. The application uses the self-contained Rust runtime; only the
  Tesseract bundle in `OCR/windows-x64` ships its own copies.
- **NSIS download fails** — Tauri downloads NSIS on the first installer build and caches it
  under `%LOCALAPPDATA%\tauri`. Allow network access or pre-install NSIS; `build-release.bat
  -NoBundle` skips the installer.
- **`build-release.bat` is blocked by PowerShell policy** — the BAT wrapper already calls
  PowerShell with `-ExecutionPolicy Bypass`; run it from a normal terminal, not from a
  restricted host.

## Linux: Tauri does not start

Install the dependencies:

```bash
sudo apt install libwebkit2gtk-4.1-dev build-essential curl wget file \
  libxdo-dev libssl-dev libayatana-appindicator3-dev librsvg2-dev patchelf
```

Check the environment:

```bash
npx tauri info
```

## Linux: Open / Reveal does not work

- `reveal` uses DBus `org.freedesktop.FileManager1.ShowItems`;
- if the file manager does not support DBus, `xdg-open` is used;
- make sure `gdbus` and `xdg-open` are installed.

## Indexing does not see files

- Check the roots and the format allowlist.
- Hidden and system folders are skipped by the scanner.
- Files above the size limit are skipped and recorded as errors.
- Symbolic links are not followed.
- There is no live watcher: run **Update** after adding files.

## Where to find errors

- The **Log** tab.
- **Indexes → Errors: N**.
- `<data>/logs/`.
- `GET /api/logs/errors`.
- A single file error does not stop indexing.

## Reset

- Settings: **Settings → Reset**.
- Index: delete it in the UI (files on disk are kept by default).
- Data: close the application and delete `<data>` manually.
- Portable build: delete the folder with the executable and `data`.
