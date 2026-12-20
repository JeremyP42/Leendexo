# Leendexo UI Guide

[Русская версия](ui-guide_rus.md)

Leendexo (Линдексо) is a local application. It does not upload documents to the internet: search,
indexing, and storage all run on your computer. The desktop build runs in a Tauri window;
the headless build opens from a local URL printed to the console
(`http://127.0.0.1:<port>/?token=...`).

The screenshots in this document use the images in `docs/screenshots/`.

## First launch

1. Start `Leendexo.exe` (desktop) or `start-server.bat` (headless build).
2. Open the **Indexes** tab.
3. Click **Create index**.
4. Enter a name, folders, and formats.
5. Save and click **Update**.
6. Open **Search** and enter a query.

If there is no data yet, search shows a hint. This is expected: create an index and index
some folders first.

---

## Search

The top bar contains **Search**, **Indexes**, **About**, and a gear button that opens **Settings**.

![Search tab](./screenshots/search-tab.png)

### Top bar

- **Index chips** select which indexes participate in the search. Click a chip to toggle it.
  A red/gray status means the index is unavailable.
- **Query field** accepts words, phrases, and operators.
- **Exclude field** removes documents containing the given words or phrases.
- **Search** runs the query. Enter in the query field does the same.

Supported syntax:

```text
lease agreement            — both words (AND by default)
lease AND agreement        — explicit AND
lease OR agreement         — either variant
lease И agreement          — Russian AND (uppercase only)
"rental payment"           — exact phrase
(lease OR rent) AND invoice — parentheses group conditions
lease -draft               — exclusion
-"old version"             — exclude a phrase
"contract_lease"           — phrase with an underscore; contract_lease_2024 does not match
```

Only uppercase `AND`, `OR`, `И`, and `ИЛИ` are operators. Lowercase words such as `and` or `и`
are searched as ordinary words. Parentheses set the order of conditions. A trailing `*` prefix
wildcard is not supported yet.

Query assistance is configured in **Settings → Search**:

- keyboard layout correction: `ljujdjh` → `договор`;
- transliteration: `dogovor` → `договор`;
- homoglyphs and leet;
- fuzzy search when the first query returns nothing.

If the query was corrected, an explanation appears below the field.

### Filters

![Search filters](./screenshots/search-filters.png)

The **Filters** button expands a panel:

- **Folders** — path and subfolders. A folder can be selected with the system picker.
- **Formats** — pdf, docx, txt, md, zip, mbox, etc.
- **Date** — modified, created, indexed, or a date inside the document.
- **Size** — range in kilobytes.
- **Source** — file, archive, email, attachment.
- **Metadata** — author/sender, tags, language.

Active filters appear as chips above the results. Remove them individually or reset all.

### Presets and history

- **Presets** save the query, exclusions, filters, and selected indexes in the browser
  (`localStorage`).
- The built-in **Office documents for the last month** preset selects office formats with a one-month modified-date range.
- Recent queries come from the server-side history in `<data>/search_history.json`, exposed by
  `GET /api/search/history`. Saving and the limit are configured in **Settings → Search**.

### Results

Two views are available:

- **Cards** — snippet, path, metadata, score, action buttons.
- **Table** — compact mode with configurable columns.

The view switch, field/column selection, column order, and preview window size are in **Settings → General → Results view**.

The search page does not scroll as a whole: the results list and the preview pane scroll
independently. The “Showing … of …” line, results-per-page selector, and pagination are fixed at
the bottom and do not move with the result rows.

In table view, every filterable column has a funnel button. Text columns accept a substring, date columns have **From** and **To**, list columns use checkboxes, and numeric columns accept min/max ranges for matches, score, words, and pages. These filters share state with the main **Filters** panel. **Reset filtering** above the table clears them all.

Each result shows:

- file name and format;
- path or container (`archive › internal path`);
- snippet with highlighted matches;
- index, date, size, author;
- match count and score;
- duplicate marker based on `content_hash`.

Actions:

- **Preview** — open the right-hand preview;
- **Open** — open the file with the system application;
- **Reveal** — show the file in the file manager;
- **Properties** — metadata and `meta_json`;
- **More** — open folder, copy path, download.

For documents inside archives and email, **Open** materializes a text version in
`cache/temp`, while **Reveal** shows the container.

### Preview

![PDF preview](./screenshots/document-preview.png)

![DOCX rendered as HTML](./screenshots/document-preview-docx.png)

![HTML email](./screenshots/document-preview-email.png)

The **Preview** button/checkbox enables the right pane. Clicking a result opens it there.

- **Original** — the document’s original presentation: PDF through PDF.js, DOCX through the
  converter, EPUB through epub.js. In an expanded window the original keeps its natural page
  width.
- **Text** — continuous text. In the expanded modal the text column widens to the available
  width.
- **HTML** — DOCX through mammoth.js; email HTML through a safe renderer. HTML mode uses the full
  modal width; wide tables scroll inside the block and do not overflow the page.
- **Expand/Collapse** — a button in the modal immediately to the left of **Open**. The window
  grows to twice its normal width but stays inside the application window with the existing
  margins.
- **← / →** — previous/next match.
- **List** — all occurrences with context.
- The counter shows `Match N / M`.
- Very large documents show a window of content around the current match instead of rendering
  the whole text, which prevents WebView from being overloaded by millions of rows.
- When highlighting is disabled in settings, the preview reports that highlighting is off
  instead of claiming the document was found by metadata.

Clicking a highlighted word jumps to that occurrence.

### Keyboard shortcuts

| Key | Action |
|---|---|
| `Enter` | Search / apply field |
| `/` | Focus the query field |
| `Esc` | Close menu, modal, or preview |
| `←` / `→` | Previous/next match in preview |
| Double-click a result | Action from settings (open/reveal/folder) |

---

## Indexes

![Indexes tab](./screenshots/indexes-tab.png)

The table shows:

- name and settings mode;
- status: ready / indexing / paused / optimizing / error;
- progress and current file;
- storage and root folders;
- document count, size, update date;
- error count.

Row actions:

- **Edit** — open the editor;
- **Search** — search only this index;
- **Pause / Resume**;
- **Stop**;
- **Update** — incremental update;
- **Optimize**;
- **Delete** — double confirmation; files on disk are not deleted by default.

**Open index** connects an existing index directory from any folder. The directory is
self-contained: `config.json`, `state.sqlite3`, and `tantivy/`. If the global SQLite
database is lost, Leendexo restores known indexes from their directories at startup.
Removing an index without deleting its files keeps it out of automatic discovery;
**Open index** adds it back.

### Create and edit

![Index editor](./screenshots/index-editor.png)

Editor tabs:

1. **General** — name, storage directory, standard/custom settings.
2. **Paths & formats** — root folders, subfolders, format allowlist, encodings,
   email attachments.
3. **Analysis & normalization** — language, morphology, stop words, synonyms, exact mode,
   text processing.
4. **Storage** — originals, text, compression, fragments, dates.
5. **Limits** — file/text/word size, timeout, archives, errors.
6. **Update** — update method, launch type, schedule, online file watching, optimization.

The JSON configuration can be opened and copied from the right side.

The **Index Summary** on the **General** tab is grouped into themed blocks:

- **General information** — name, id, status, storage, roots, formats, settings mode, dates,
  schema version, and whether reindexing is required.
- **Source data** — total number and size of all files in the root directories (scanned when the
  editor opens), plus the number and size of files considered by the indexer during the last run.
  The indexer only counts allowed formats and exclusion rules, so its values can be lower.
- **Index** — documents in the index, regular files, documents extracted from archives and
  attachments, index size on disk, indexed source bytes, chunks, characters, and errors.
- **Indexing process** — last task, result, finish date, processed, indexed, skipped, errors,
  and total time.
- **Last-run stages** — scanning, reading/hashes, extraction, OCR, chunking, SQLite, Tantivy,
  and commit.
- **On-disk structure** — `config.json`, `state.sqlite3`, `tantivy/`, `cache/`, `logs/`.

The summary is stored with the index and survives restarts.

If an index uses **standard settings**, the other parameters come from
**Settings → Indexing · template**. Root folders and formats are still configured per index.

### Indexing status

While an index is being built or updated, a status pill appears in the top bar with the
operation name, progress bar, and percentage. Clicking it opens a popover below the pill:

- index name and total files;
- files already indexed, processed, skipped, and errors;
- CPU, system RAM, and GPU utilization;
- start time and estimated completion time;
- elapsed and remaining time;
- current file;
- **Pause/Resume** and **Cancel** buttons for the current task.

The estimate is based on the average processing rate and is updated while indexing runs.

### Indexing errors

The **Errors: N** link opens the list of problematic files. For each error:

- **Retry** — clear the error, remove the ignore flag, and run an incremental update;
- **Ignore** — stop indexing this path;
- **Retry all** — clear errors and ignore flags.

A single broken file does not stop indexing.

---

## Extractors

Extractors are available in **Settings → Extractors**, between Search and Server.

![Extractors tab](./screenshots/extractors-tab.png)

An extractor card shows:

- name, version, id;
- supported formats;
- capabilities (text, metadata, pages, list, extract);
- priority and timeout;
- status and note.

Buttons:

- **Manifest** — JSON manifest and a `json-stdio` protocol example;
- **Test** — choose a file and inspect the extracted text;
- **Enable/Disable** — the state is persisted.

Built-in extractors: PDF, DOC/DOCX, XLS/XLSX/XLSM, PPT/PPTX, MPP, ODT/ODS/ODP, VSD/VSDX,
DjVu, PNG/JPEG/JFIF/BMP/TIFF/WebP/GIF with EXIF, TXT/MD/JSON/XML/YAML, source code,
HTML/MHT, RTF, EPUB, ZIP/JAR/7Z/RAR/ISO/TAR,
MBOX/EML/PST. Office files are detected by their package contents, so a renamed Visio or MHTML file is routed correctly.

Installing an external extractor: create a folder in `extractors/user` with `manifest.json`
and an executable. The protocol is documented in `docs/extractor-protocol.md` inside the portable
package.
The isolated host process is not connected to indexing yet, so manifests placed there are not
executed in the current build.

---

## Journal

The journal opens from the core status pill in the top bar.

![Journal tab](./screenshots/journal-tab.png)

The journal shows core, indexing, extractor, and maintenance events.

- Filter by level: all / info / warn / error.
- Filter by index.
- Active tasks with progress and pause/stop buttons.
- **Export CSV**.
- Errors are highlighted; the error counter is visible in the top bar.

Events arrive through SSE `/api/events`. The journal updates automatically.

---

## Settings

![Settings window](./screenshots/settings-tab.png)

Sections:

### General

- double-click action;
- hidden and system folders (stored; the current scanner skips hidden and system directories
  regardless);
- language, theme (system, dark, light, corporate dark, corporate light), date format, time,
  font size;
- results view, density, card fields/table columns;
- results per page;
- table/cards default, default document preview, highlighting.

### Indexing · template

Defaults for indexes using standard settings: formats, encodings, analysis, storage,
limits, archives, email, updates, maintenance. Automatic updates can use an interval or
selected weekdays with a start time; manual mode disables scheduled updates. The **OCR**
subsection controls recognition, the engine (Tesseract, PaddleOCR, or automatic selection),
languages, target formats (PDF, DjVu, images), model quality (`best`/`fast`), OCR cores (4 by
default), per-document threads, DPI, the minimum text length, and minimum image resolution/size
for OCR. Language models are downloaded separately for the selected quality; PaddleOCR models
and the ONNX runtime live in `OCR/paddle`.

**Recognise mixed languages word by word** (`ocr.mixed_language_words`, on by default) applies to
Tesseract: each language selected in OCR languages runs as a separate pass, and words from all
passes are merged by their coordinates and confidence. Russian and English words can therefore
alternate in one line, which matters for screenshots, images, PDF and DjVu scans, and hybrid
Paddle + Tesseract runs. A failed language pass is skipped while the others continue; the OCR time
grows with the number of languages. Uncheck the option to use one combined `rus+eng` pass as
before. PaddleOCR is not affected.

### Resources & cache

- cache limit and TTL (stored; the document preview cache size is applied);
- clean temp on exit;
- standard/large file worker pools and the large-file threshold;
- four independent directories (data, cache, temp, logs), each with a folder picker;
- performance mode, threads, memory, priority. The mode selects a recommended preset
  (maximum speed, balanced, background) and makes the values read-only; **Custom** allows
  manual editing. Indexing/search threads and the indexing memory limit apply after restart.

### Search

Keyboard layout, homoglyphs, transliteration, leet, fuzzy search, and maximum typo distance.
These settings do not require reindexing.

Search history can be enabled or disabled, limited to a chosen number of queries, and cleared.
Queries are stored in `data/search_history.json`.

### Server

Choose a local or remote server. A remote server is specified by URL and access token.
The local server supports additional API tokens with `read`, `editor`, or `admin` scope, an
expiry date, and a list of accessible indexes; a token is shown once after creation and can be
edited later. `read` tokens see only their allowed indexes and can search and read documents.
`editor` tokens can also configure and update those indexes but cannot create or delete them.
Server settings, logs, extractors, and token management require `admin`. Access can be limited
to localhost, the whole LAN, or a custom list of `IP/mask` networks; network changes require a
restart.

### API

Reference of the main endpoints. Full API documentation is available in the project repository.

The **Save**, **Reset**, and `app.json` JSON panel buttons are at the top.

---

## About

![About tab](./screenshots/about-tab.png)

The **About** tab is a built-in quick reference:

- quick start for creating and updating an index;
- search syntax, filters, and presets;
- index editor tabs and settings sections;
- preview modes and supported document formats;
- data locations, desktop/server modes, and documentation links.

It is available in both languages and does not change or save any settings.

---

## Desktop mode and tray

- The Tauri window loads the local server, so the interface is identical to browser mode.
- Closing the window exits the application by default. Set **Settings → General → Close
  action** to **Hide to tray** to keep indexing in the background.
- Tray menu:
  - **Open window**;
  - **Pause indexing**;
  - **Resume indexing**;
  - **Quit** — stops the server and background tasks.
- On exit, temporary files are cleaned according to `clean_temp_on_exit`.

---

## Common workflows

### Create the first index

1. **Indexes → Create index**.
2. Enter a name and storage folder.
3. **Paths & formats → Choose folders**.
4. Select formats.
5. **Save**.
6. **Update** in the index row.
7. Wait for the **Ready** status.
8. **Search** → enter a query.

### Find a document and jump to a match

1. Enter a query and press Enter.
2. Click a result to open the preview.
3. Press **→** to go to the next match.
4. **List** lets you choose a specific occurrence.
5. **Open** or **Reveal**.

### Refine results

1. Enable **Filters**.
2. Select a format, folder, or date.
3. Remove unneeded indexes with chips.
4. Save as a **Preset**.

### Stop indexing

- In the index row: **Pause** or **Stop**.
- In the tray: **Pause indexing** (all active tasks).
- In the journal: **Stop** on a task.

### Ignore a problematic file

1. **Indexes → Errors: N**.
2. **Ignore**.
3. The file is skipped on the next update.
4. **Retry all** removes the ignore flag.

### PDF, DOCX, EPUB, and HTML email

- **PDF** in **Original** mode is rendered by PDF.js: page canvas plus a transparent text
  layer. **Original / Text / HTML** switch the display mode. Next/Prev work across
  highlighted matches.
- **DOCX** in HTML mode is converted by mammoth.js; the result is sanitized by DOMPurify.
  Next/Prev work across matches in the HTML.
- **HTML email** is sanitized by DOMPurify: scripts, iframes, forms, and inline handlers are
  removed; remote tracker images are replaced with a placeholder.
- **EPUB** in **Original** mode is rendered by epub.js in a sandboxed iframe; page turning
  and chapter navigation work.
- Documents inside archives use text mode (including 7z/ZIP contents).

### Interface width

**Settings → General → Interface width**:

- **Full width** — the default; content stretches to the window;
- **1180 px** — compact column.

### JSON in the tab row

In the index editor the button is **config.json**; in settings it is **app.json**. Both are
at the right end of the tab row and open a side panel with JSON.



