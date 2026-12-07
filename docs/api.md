# HTTP API

[Русская версия](api_rus.md)

The base address is dynamic: desktop and headless modes choose a free port
(`127.0.0.1:<port>`). `8420` is used only with an explicit `--port 8420` (or a configured
`web.port`).

## Authentication

Every `/api/*` route except `/api/health` requires a token from `<data>/.api-token`:

```http
X-Leendexo-Token: <token>
```

or `?token=<token>`. The desktop window opens with the token in the URL; the headless server
prints `Authenticated UI: ...` to the console. `/api/health` is public.

The built-in token has `admin` scope and access to every index. Additional tokens created
through `/api/tokens` have `read`, `editor`, or `admin` scope, an optional expiry, and an index
list. When the list is omitted (`index_ids: null`) the token sees every index, including ones
created later; an empty list denies all indexes.

- `read` — use accessible indexes only: search, documents, status.
- `editor` — also configure accessible indexes and start updates, but cannot create or delete
  indexes.
- `admin` — access server settings, logs, extractors, and token management.

If `web.mode` is `lan` or `custom`, requests are additionally checked against the client IP;
loopback is always allowed. `custom` uses the `web.allowed_networks` list of `IP/mask` entries.

All responses are JSON. Errors have the form:

```json
{"error":{"message":"not found: document"}}
```

## Service

| Method | Path | Purpose |
|---|---|---|
| GET | `/api/health` | core status, versions, index/document counts |
| GET | `/api/auth` | scope of the calling token and accessible indexes |
| GET | `/api/system/usage` | CPU, RAM, and GPU utilization (`cpu_percent`, `memory_used`, `memory_total`, `memory_percent`, `gpu_percent`) |
| GET | `/api/settings` | settings, versions, platform, listen address |
| PUT | `/api/settings` | save the full application config (`AppConfig`, `admin` only) |
| POST | `/api/settings/reset` | reset settings to defaults (`admin` only) |
| GET | `/api/events` | SSE: `hello`, `progress`, `task_*`, `log`, `search`, `index_*` (accessible indexes only) |
| GET | `/api/tokens` | list API tokens (hashes and metadata, never the token) |
| POST | `/api/tokens` | create a token: `{name, scope: "read"\|"editor"\|"admin", expires_days, index_ids}` |
| PATCH | `/api/tokens/{id}` | update name, scope, expiry, and accessible indexes |
| DELETE | `/api/tokens/{id}` | delete a token |

Creating a token returns the secret exactly once:

```json
{
  "item": {
    "id": "tok_...",
    "name": "Laptop",
    "scope": "editor",
    "index_ids": ["idx_..."],
    "expires_at": 0
  },
  "token": "lx_..."
}
```

`GET /api/settings` returns:

```json
{
  "app": {"schema_version": 22, "web": {"bind": "127.0.0.1", "port": 0}, "...": "..."},
  "versions": {"core": "2.7.55", "tantivy": "0.22.1", "sqlite": "<sqlite version>"},
  "platform": "windows",
  "listen": "127.0.0.1:8420"
}
```

`PUT /api/settings` accepts the `app` object itself. The response reports
`{"saved": true, "restart_required": bool, "app": ...}`; bind, port, network, resource, and
path changes require a restart.

## Indexes

| Method | Path |
|---|---|
| GET | `/api/indexes` |
| POST | `/api/indexes` |
| POST | `/api/indexes/open` |
| GET | `/api/indexes/{id}` |
| PATCH | `/api/indexes/{id}` |
| DELETE | `/api/indexes/{id}?delete_files=false` |
| POST | `/api/indexes/{id}/update` `{mode:"incremental"\|"full"\|"repair"}` |
| POST | `/api/indexes/{id}/full-reindex` — alias of `/update` |
| POST | `/api/indexes/{id}/rebuild` — alias of `/update` |
| POST | `/api/indexes/{id}/repair` — alias of `/update` |
| POST | `/api/indexes/{id}/pause` |
| POST | `/api/indexes/{id}/resume` |
| POST | `/api/indexes/{id}/cancel` |
| POST | `/api/indexes/{id}/stop` — alias of `/cancel` |
| POST | `/api/indexes/{id}/optimize` |
| GET | `/api/indexes/{id}/status` |
| GET | `/api/indexes/{id}/source-stats` — files and size in the index source directories |
| GET | `/api/indexes/{id}/errors` |
| GET | `/api/indexes/{id}/stats` |
| POST | `/api/indexes/{id}/errors/{error_id}/retry` |
| POST | `/api/indexes/{id}/errors/{error_id}/ignore` |
| POST | `/api/indexes/{id}/errors/retry-all` |

Create an index:

```json
{
  "name": "Documents",
  "storage_dir": "D:/Indexes/documents",
  "roots": [{"id": "root_1", "path": "D:/Docs", "include_subdirs": true}],
  "formats": {"mode": "allowlist", "list": ["txt", "md", "pdf", "docx", "zip", "mbox"]},
  "settings_mode": "standard",
  "custom": null
}
```

`storage_dir` is optional and defaults to `<data>/indexes/{id}`. `settings_mode` is `standard`
or `custom`; `custom` accepts the full `CustomSettings` object (analysis, storage, limits,
archives, email, update, maintenance, OCR).

`GET /api/indexes/{id}/source-stats` walks the index roots and returns
`{"files": N, "bytes": M}` — the total number and size of all files, including unsupported
formats and nested directories. This differs from `source_files` / `source_bytes` of the last
run: the indexer only counts allowed formats and exclusion rules.

`POST /api/indexes/open` takes `{"path": "D:/Backup/index"}` and connects a self-contained
index directory (`config.json`, `state.sqlite3`, `tantivy/`).

An index object returned by `GET /api/indexes` contains the configuration plus live state:
`status` (`ready`, `indexing`, `paused`, `optimizing`, `error`), `progress`, `current_file`,
`speed`, `processed` / `total`, `files_indexed`, `files_skipped`, `errors`, `docs` (documents
in the index), `file_docs` (regular files), `embedded_docs` (documents from archives and
attachments), `size` (index size on disk), `source_files` / `source_bytes` (indexer data from
the last run), `indexed_bytes` (indexed source bytes), `chunks`, `chars`, `last_update`, and
`reindex_required`.

Update returns `202 Accepted` with `{"status": "started", "mode": "incremental"}`. `/full-reindex`,
`/rebuild`, and `/repair` are aliases of `/update` (the mode still comes from the body), and
`/stop` is an alias of `/cancel`. Pause, resume, cancel, and optimize return a short status
object, or `409` when there is no matching active task.

## Search

`POST /api/search`

```json
{
  "query": "lease agreement",
  "exclude": "draft",
  "index_ids": ["idx_1"],
  "filters": {
    "paths": [{"path": "D:/Docs", "sub": true}],
    "formats": ["pdf"],
    "sources": ["file"],
    "date_field": "modified",
    "date_from": "2024-01-01",
    "date_to": "2024-12-31",
    "size_min": 1024,
    "size_max": 10485760,
    "matches_min": 2,
    "score_min": 20,
    "words_min": 100,
    "pages_min": 1,
    "author": "ivanov",
    "name": "contract",
    "path_text": "docs",
    "tags": [],
    "lang": "ru"
  },
  "sort": "rel",
  "page": 0,
  "per_page": 20,
  "hints": {"fix_layout": true, "translit": false, "fuzzy": true}
}
```

`sort` accepts `rel`, `name`, `format`, `index`, `path`, `modified`, `created`, `size`,
`author`, `words`, `matches`, `score`, `source`, `tags`, and `firstpage`. Append `_desc` for
descending order and `_asc` to force ascending; unknown values fall back to relevance. `page`
is zero-based.

Response:

```json
{
  "total": 7,
  "took_ms": 3.1,
  "query": "lease agreement",
  "terms": ["lease", "agreement"],
  "notes": [],
  "session_id": "…",
  "match_total": 48,
  "match_processed": 48,
  "match_done": true,
  "results": [{
    "doc_id": "doc_…",
    "index_id": "idx_1",
    "index_name": "Documents",
    "title": "…",
    "name": "contract.docx",
    "path": "D:/Docs/contract.docx",
    "container": null,
    "inner": null,
    "path_host": "d:/docs/contract.docx",
    "format": "docx",
    "source_type": "file",
    "size": 10240,
    "modified_at": 1700000000000,
    "created_at": 1690000000000,
    "indexed_at": 1700000001000,
    "content_date": null,
    "author": "Ivanov",
    "tags": ["lang:ru"],
    "score": 2.3,
    "pct": 100,
    "match_count": 4,
    "snippet": {"text": "…", "matches": [{"start": 10, "end": 17}]},
    "duplicate_count": 0,
    "word_count": 850,
    "page_count": 3
  }]
}
```

Set `all_results: true` to count matches across the whole result set; progress is available
from `/api/search/sessions/{id}/matches` (`processed`, `total`, `done`).

Related routes:

| Method | Path | Purpose |
|---|---|---|
| POST | `/api/search/refine` | same body; refine an existing query |
| POST | `/api/query/assist` | `{query, hints}` → corrected query and suggestions |
| GET | `/api/search/history` | saved query history |
| DELETE | `/api/search/history` | clear query history |
| GET | `/api/search/sessions/{id}` | stored session results |
| GET | `/api/search/sessions/{id}/matches` | match-count progress (`processed`, `total`, `done`) |

## Documents

| Method | Path |
|---|---|
| GET | `/api/documents/{id}?index_id=…` |
| GET | `/api/documents/{id}/content?index_id=…` |
| GET | `/api/documents/{id}/icon?index_id=…` |
| GET | `/api/documents/{id}/matches?index_id=…&query=…` |
| GET | `/api/documents/{id}/snippet?index_id=…&query=…` |
| POST | `/api/documents/{id}/open?index_id=…` |
| POST | `/api/documents/{id}/reveal?index_id=…` |
| POST | `/api/documents/{id}/folder?index_id=…` |
| GET | `/api/documents/{id}/download?index_id=…` |

`open`, `reveal`, and `folder` run on the machine that hosts the server. For a virtual
document, the text is materialized in `cache/temp/{doc_id}`. `download` returns an attachment
with a UTF-8 filename. `icon` returns the native file icon for top-level documents.

`content` returns the preview payload: `text`, `chunks`, `html_body`, `source`
(`sqlite` or `index`), `full_text`, `too_large`, `size_limit_mb`, and `chars`. The preview size
limit is `ui.preview_max_mb` (20 MB by default).

## OCR

| Method | Path | Purpose |
|---|---|---|
| GET | `/api/ocr/status` | Tesseract/PDFium availability and model state |
| GET | `/api/ocr/languages?model=best\|fast` | available and installed language data |
| POST | `/api/ocr/languages` | `{languages: ["rus","eng"], model}` → install models |
| GET | `/api/ocr/paddle/status` | PaddleOCR models and runtime state |
| POST | `/api/ocr/paddle/ensure` | download missing PaddleOCR models |

## Extractors

| Method | Path |
|---|---|
| GET | `/api/extractors` |
| GET | `/api/extractors/{id}/manifest` |
| POST | `/api/extractors/{id}/test` `{path}` |
| POST | `/api/extractors/{id}/enable` |
| POST | `/api/extractors/{id}/disable` |
| GET | `/api/extractors/protocol` |
| GET | `/api/extractors/install-info` |

`test` returns extraction statistics and the first 1200 characters of the extracted text.

## Journal

| Method | Path |
|---|---|
| GET | `/api/logs?level=all|info|warn|error&index_id=&limit=` |
| GET | `/api/logs/errors` |
| GET | `/api/logs/export?format=csv|json` |

`limit` defaults to 300 for the list and 5000 for JSON export.

## Application data

| Method | Path |
|---|---|
| GET | `/api/data` |
| POST | `/api/data/open` |
| POST | `/api/data/move` `{path}` |

`move` schedules a migration: data is copied on the next start, then the application switches
to the new directory through `location.txt`. The target must not already contain
`app.sqlite3`, must differ from the current directory, and must not be nested inside it.

## File system (folder pickers)

| Method | Path |
|---|---|
| GET | `/api/fs/roots` |
| GET | `/api/fs/list?path=…` |
| GET | `/api/fs/validate?path=…` |

## Static files

`GET /` and every non-API path serve `frontend/dist`. In desktop mode the same files are
embedded in the executable; in development Vite serves the UI.

