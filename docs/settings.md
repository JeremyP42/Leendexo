# Settings

[Русская версия](settings_rus.md)

All settings are stored on disk: global settings in `<data>/app.json`, index settings in
`config.json` inside the index storage directory. Nothing is kept only in memory.

The UI groups global settings into the tabs **General**, **Indexing**, **Resources**,
**Search**, **Extractors**, **Server**, and **API**. The `app.json` button at the end of the tab
row opens the raw JSON. Index settings are edited in the index editor, whose `config.json`
button works the same way.

## Global settings

- `web.bind` — `127.0.0.1` by default. `0.0.0.0` or `::1` only when set explicitly.
- `web.mode` — `local`, `lan`, or `custom`; `web.allowed_networks` is the list of `IP/mask`
  entries used by the custom mode. Loopback is always allowed.
- `web.port` — `0` by default (free port); `8420` only when set explicitly.
- The API token is always required. The built-in token lives in `<data>/.api-token` and is sent
  as `X-Leendexo-Token` or `?token=`. Additional tokens are stored in the database with
  `read`/`editor`/`admin` scope, an optional expiry, and a list of accessible indexes.
- `paths.data_dir`, `cache_dir`, `temp_dir`, `logs_dir` — each directory can be changed
  separately. By default data, cache, temporary files, and logs all live under `<data>`
  (`cache/`, `cache/temp/`, `logs/`).
- `ui` — language, theme (`auto`, `dark`, `light`, `corporate-dark`, `corporate-light`), date
  format, font size, results view, card fields/table columns, results per page, preview size,
  interface width, and `preview_max_mb` (20 MB by default). Files larger than
  `preview_max_mb` are not loaded into the text preview; downloading and the original view are
  not limited. The Expand button temporarily widens the modal to `min(1880px, 100vw - 36px)`;
  HTML mode always uses the available width.
- `general` — double-click action, hidden and system files, close-window action (`exit` by
  default or `tray`), and search history (`save_search_history`, `search_history_limit`).
  History is stored in `<data>/search_history.json`.
- `cache` — cache size limit, TTL, temp cleanup on exit, and the in-memory document preview
  cache size used by the interface.
- `resources` — performance mode, indexing/search threads, memory limits, parallel extractors
  (`parallel_extractors`, `parallel_large_extractors`, `large_file_mb`), read-ahead budget
  (`read_ahead_mb`), and SQLite readers (`sqlite_readers`). The mode selects a preset; **Custom**
  allows manual values. Thread and memory changes apply after a restart. The indexing progress
  popup shows live CPU, system RAM, and GPU utilization.
- `search_hints` — keyboard layout, mixed layout, transliteration, homoglyphs, leet, fuzzy
  search, and maximum typo distance.
- `index_template` — defaults for indexes that use standard settings.
- `index_template.exclusions` — global glob exclusions. Excluded directories are not traversed;
  templates may use `/`. The same patterns apply inside archives, for example
  `**/META-INF/maven/**` skips Maven metadata in JAR files.
- `index_template.traversal` — traversal order: `auto` (by disk type), `size` (small files
  first), or `directory`.
- `index_template.fast_fingerprint` — compare copies by size and a few file windows instead of
  hashing the whole file. `false` enables the strict full-hash check.
- `index_template.remove_missing` — remove documents for files that no longer exist. If an index
  root is unavailable, cleanup is skipped.
- `index_template.usn_journal` — use the Windows USN journal for partial scanning. Requires
  administrator rights; otherwise a normal walk is performed.
- `index_template.ocr` — OCR settings: `enabled`, `engine` (`tesseract` or `paddle`),
  `auto_engine`, `mixed_language_words`, `formats`, `languages`, `threads`, `cores`, `dpi`,
  `min_chars`, `model` (`best` or `fast`), `min_width`, `min_height`, `min_image_kb`, `max_pages`,
  and `paddle`. `mixed_language_words` (default `true`; the legacy key `MixedLanguageWords` is
  accepted) enables word-level mixed-language OCR for Tesseract: every language from `languages`
  is recognised in a separate pass and the results are merged by word coordinates and confidence,
  so Russian and English words can alternate within one line. A failed language pass is skipped
  when another one succeeds; a single language uses one pass as before. Time grows with the
  number of languages. PaddleOCR is not affected.
  `cores` limits how many Tesseract processes run at once (4 by default); `threads` controls
  parallel page batches inside one document. `dpi` is the render resolution: 100–150 is faster,
  200 is the recommended balance, 300–400 is more accurate for small print. `max_pages` limits
  pages per PDF/DjVu (0 = all). `paddle` configures the second engine: `languages`
  (`rus+eng` for Cyrillic PP-OCRv5 plus Latin, `eng` for Latin and Chinese), `threads`, `dpi`
  (300 by default), `box_threshold`, `text_score`, `unclip_ratio`, `max_side_len` (1600 by
  default), `preprocess`, and `detect_rotation`. Models and the ONNX runtime live in
  `OCR/paddle`. Images smaller than `min_width`×`min_height` or `min_image_kb` are not sent to
  OCR.

## Index settings

- `roots` — folders, subfolders, and per-root exclusions.
- `formats` — allowlist or all formats.
- `settings_mode` — `standard` (uses the template) or `custom`.
- `custom.analysis` — language, morphology, stop words, synonyms, user dictionary, and exact
  mode.
- `custom.storage` — originals, extracted text (`none`/`snippets`/`chunks`/`full`),
  compression (`none`/`zstd`/`lz4`), fragment size, and dates. The setting controls only SQLite
  content: full-text search always uses Tantivy, while preview, attachment export, and match
  highlighting fall back to the Tantivy docstore when text is not stored in SQLite.
  `snippets` keeps short fragments for the result table.
- `custom.normalization` — line endings, control characters, ANSI, HTML entities, and related
  options.
- `custom.limits` — source file, extracted text, and token limits, extractor timeout, and
  error-collection flags. By default no more than 20 MB of extracted text is stored per file.
- `custom.archives` — depth, entry count, and inner file size limits.
- `custom.emails` — index email attachments.
- `custom.update` — startup behaviour, file watching, `auto`/`manual` mode, and the schedule
  (`interval`/`days`, weekdays, start time).
- `custom.maintenance` — optimization on idle/after major updates and the deleted-percent
  threshold.
- `custom.ocr` — OCR requirements for the index in custom mode (same fields as the template).
- `last_run` — statistics of the last indexing run: processed, indexed, skipped, errors, time,
  cancellation flag, and `stages` (scan, read, extract, OCR render, OCR, chunks, SQLite,
  Tantivy, commit) plus OCR file/page counts.
- `schema_version` — application version that created the index; `index_schema` — numeric schema
  version. If `index_schema` is outdated, the API and UI report that a full reindex is required;
  starting it recreates the old storage.

## Changes that require reindexing

- analyzer language and morphology;
- normalization;
- encodings;
- chunk format, text storage mode, and compression;
- the set of indexed formats;
- OCR formats, OCR languages, OCR model quality (`best`/`fast`), DPI, and minimum text length.

Filters, sorting, query hints, and interface settings do not require reindexing.

## Server and clients

**Settings → Server** selects a local or remote server. A remote server is specified by URL and
access token. For the local server, additional API tokens are created with **read-only** and
**admin** scopes; a token is shown once after creation. `read` clients can search and read
documents but cannot change settings, indexes, or tokens.

For network access, choose localhost, the whole LAN, or a custom list of `IP/mask` networks.
Any change to bind, port, or network mode requires a restart.

## Implementation status

Some advanced fields are persisted and validated but are not yet consumed by the indexing
pipeline. This table reflects the current build.

| Setting | Status |
|---|---|
| `web.*`, tokens, network modes | Applied |
| `paths.*` | Applied |
| `ui.*`, `general.close_action`, `general.double_click_action`, `general.save_search_history`, `general.search_history_limit` | Applied (interface) |
| `general.index_hidden_files`, `general.exclude_system_dirs` | Stored only; the scanner skips hidden and system directories unconditionally |
| `cache.clean_temp_on_exit`, `document_cache_size` | Applied; `cache_max_gb` and `cache_ttl_days` do not limit the cache |
| `resources.*` (threads, memory, extractors, read-ahead, SQLite readers) | Applied |
| `search_hints.*` | Applied |
| `index_template.formats`, `exclusions`, `traversal`, `fast_fingerprint`, `remove_missing`, `usn_journal` | Applied |
| `index_template.ocr.*`, OCR engine and language downloads | Applied |
| `archives.*`, `emails.index_attachments`, file-size/text-size limits, extractor timeout | Applied |
| `storage.extracted_text`, `storage.compression` | Applied |
| `update.mode`, `schedule`, `interval_minutes`, `days`, `time` (auto-update) | Applied |
| `analysis.language` | Applied |
| `analysis.morphology`, `stop_words`, `synonyms`, `user_dict`, `exact_mode` | Stored only |
| `storage.store_originals`, `max_fragment_kb`, `file_dates` | Stored only |
| `normalization.*`, `encodings.allowed` | Stored only; text is normalized automatically |
| `limits.max_token_length`, `skip_unreadable`, `collect_errors` | Stored only; analyzer limit is 64 characters |
| `update.on_startup`, `update.watch` | Stored only; no file-system watcher |
| `maintenance.*` | Stored only; optimize manually or from the index row |
| `ui.language` values other than `ru`/`en` | Listed in the selector, currently fall back to English |

## Defaults

```text
store_originals       = false
chunk                 = 20 000 characters
max_source_file       = 2048 MB
max_extracted_text    = 20 MB
extractor_timeout     = 120 s
archive_depth         = 2
archive_entries       = 100 000
archive_inner_file    = 512 MB
ocr                   = on, tesseract, rus+eng, dpi 200, model best,
                        cores 4, threads 2, min 200×200 px, min 10 KB
update                = manual, interval 60 min, time 03:00
optimize_on_idle      = true
optimize_deleted      = 20 %
```
