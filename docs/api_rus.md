# HTTP API

[English version](api.md)

Базовый адрес динамический: desktop и headless выбирают свободный порт
(`127.0.0.1:<port>`). `8420` используется только при явном `--port 8420` (или заданном
`web.port`).

## Авторизация

Все `/api/*`, кроме `/api/health`, требуют токен из `<data>/.api-token`:

```http
X-Leendexo-Token: <token>
```

или `?token=<token>`. Desktop открывает окно с токеном в URL; headless печатает
`Authenticated UI: ...` в консоль. `/api/health` публичный.

Встроенный токен имеет уровень `admin` и доступ ко всем индексам. Дополнительные токены,
созданные через `/api/tokens`, имеют уровень `read`, `editor` или `admin`, необязательный
срок действия и список индексов. Если список не задан (`index_ids: null`), токен видит все
индексы, в том числе созданные позже; пустой список запрещает все индексы.

- `read` — только пользование индексом: поиск, документы, просмотр состояния.
- `editor` — дополнительно настройка доступных индексов и запуск обновления, но без
  создания и удаления индексов.
- `admin` — доступ к настройкам сервера, журналу, экстракторам и управлению токенами.

Если `web.mode` равен `lan` или `custom`, запросы дополнительно проверяются по IP клиента;
loopback разрешён всегда. `custom` использует список `web.allowed_networks` из записей
`IP/маска`.

Все ответы — JSON. Ошибки:

```json
{"error":{"message":"not found: документ"}}
```

## Служебные

| Метод | Путь | Назначение |
|---|---|---|
| GET | `/api/health` | статус ядра, версии, количество индексов и документов |
| GET | `/api/auth` | уровень текущего токена и доступные индексы |
| GET | `/api/system/usage` | загрузка ЦПУ, ОЗУ и ГПУ (`cpu_percent`, `memory_used`, `memory_total`, `memory_percent`, `gpu_percent`) |
| GET | `/api/settings` | настройки, версии, платформа, адрес прослушивания |
| PUT | `/api/settings` | сохранить полный конфиг приложения (объект `AppConfig`, только `admin`) |
| POST | `/api/settings/reset` | сбросить настройки (только `admin`) |
| GET | `/api/events` | SSE: `hello`, `progress`, `task_*`, `log`, `search`, `index_*` (только доступные индексы) |
| GET | `/api/tokens` | список API-токенов (хэши и метаданные, без самого токена) |
| POST | `/api/tokens` | создать токен: `{name, scope: "read"\|"editor"\|"admin", expires_days, index_ids}` |
| PATCH | `/api/tokens/{id}` | изменить имя, уровень, срок действия и доступные индексы |
| DELETE | `/api/tokens/{id}` | удалить токен |

Секрет токена возвращается только при создании:

```json
{
  "item": {
    "id": "tok_...",
    "name": "Ноутбук",
    "scope": "editor",
    "index_ids": ["idx_..."],
    "expires_at": 0
  },
  "token": "lx_..."
}
```

`GET /api/settings` возвращает:

```json
{
  "app": {"schema_version": 22, "web": {"bind": "127.0.0.1", "port": 0}, "...": "..."},
  "versions": {"core": "2.7.55", "tantivy": "0.22.1", "sqlite": "<версия sqlite>"},
  "platform": "windows",
  "listen": "127.0.0.1:8420"
}
```

`PUT /api/settings` принимает сам объект `app`. Ответ:
`{"saved": true, "restart_required": bool, "app": ...}`. Изменения bind, порта, сетевого
режима, ресурсов и путей требуют перезапуска.

## Индексы

| Метод | Путь |
|---|---|
| GET | `/api/indexes` |
| POST | `/api/indexes` |
| POST | `/api/indexes/open` |
| GET | `/api/indexes/{id}` |
| PATCH | `/api/indexes/{id}` |
| DELETE | `/api/indexes/{id}?delete_files=false` |
| POST | `/api/indexes/{id}/update` `{mode:"incremental"\|"full"\|"repair"}` |
| POST | `/api/indexes/{id}/full-reindex` — алиас `/update` |
| POST | `/api/indexes/{id}/rebuild` — алиас `/update` |
| POST | `/api/indexes/{id}/repair` — алиас `/update` |
| POST | `/api/indexes/{id}/pause` |
| POST | `/api/indexes/{id}/resume` |
| POST | `/api/indexes/{id}/cancel` |
| POST | `/api/indexes/{id}/stop` — алиас `/cancel` |
| POST | `/api/indexes/{id}/optimize` |
| GET | `/api/indexes/{id}/status` |
| GET | `/api/indexes/{id}/source-stats` — файлы и размер в исходных директориях |
| GET | `/api/indexes/{id}/errors` |
| GET | `/api/indexes/{id}/stats` |
| POST | `/api/indexes/{id}/errors/{error_id}/retry` |
| POST | `/api/indexes/{id}/errors/{error_id}/ignore` |
| POST | `/api/indexes/{id}/errors/retry-all` |

Создание индекса:

```json
{
  "name": "Документы",
  "storage_dir": "D:/Indexes/documents",
  "roots": [{"id": "root_1", "path": "D:/Docs", "include_subdirs": true}],
  "formats": {"mode": "allowlist", "list": ["txt", "md", "pdf", "docx", "zip", "mbox"]},
  "settings_mode": "standard",
  "custom": null
}
```

`storage_dir` можно не указывать — по умолчанию `<data>/indexes/{id}`. `settings_mode` —
`standard` или `custom`; `custom` принимает полный объект `CustomSettings` (analysis, storage,
limits, archives, email, update, maintenance, OCR).

`GET /api/indexes/{id}/source-stats` обходит корневые директории индекса и возвращает
`{"files": N, "bytes": M}` — общее число и размер всех файлов, включая неподдерживаемые
форматы и вложенные каталоги. Это не то же самое, что `source_files` / `source_bytes`
последнего запуска: индексатор учитывает только разрешённые форматы и правила исключений.

`POST /api/indexes/open` принимает `{"path": "D:/Backup/index"}` и подключает
самодостаточный каталог индекса (`config.json`, `state.sqlite3`, `tantivy/`).

Объект индекса из `GET /api/indexes` содержит конфигурацию и живое состояние: `status`
(`ready`, `indexing`, `paused`, `optimizing`, `error`), `progress`, `current_file`, `speed`,
`processed` / `total`, `files_indexed`, `files_skipped`, `errors`, `docs` (документов в
индексе), `file_docs` (обычных файлов), `embedded_docs` (документов из архивов и вложений),
`size` (размер индекса на диске), `source_files` / `source_bytes` (данные индексатора по
последнему запуску), `indexed_bytes` (объём проиндексированных исходников), `chunks`, `chars`,
`last_update` и `reindex_required`.

Обновление возвращает `202 Accepted` и `{"status": "started", "mode": "incremental"}`.
`/full-reindex`, `/rebuild` и `/repair` — алиасы `/update` (режим всё равно берётся из тела), а
`/stop` — алиас `/cancel`. Пауза, продолжение, отмена и оптимизация возвращают короткий статус
или `409`, если подходящей активной задачи нет.

## Поиск

`POST /api/search`

```json
{
  "query": "договор аренды",
  "exclude": "черновик",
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
    "author": "иванов",
    "name": "договор",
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

`sort` принимает `rel`, `name`, `format`, `index`, `path`, `modified`, `created`, `size`,
`author`, `words`, `matches`, `score`, `source`, `tags` и `firstpage`. Суффикс `_desc` задаёт
обратный порядок, `_asc` — принудительный прямой; неизвестные значения дают релевантность.
`page` считается с нуля.

Ответ:

```json
{
  "total": 7,
  "took_ms": 3.1,
  "query": "договор аренды",
  "terms": ["договор", "аренд"],
  "notes": [],
  "session_id": "…",
  "match_total": 48,
  "match_processed": 48,
  "match_done": true,
  "results": [{
    "doc_id": "doc_…",
    "index_id": "idx_1",
    "index_name": "Документы",
    "title": "…",
    "name": "договор.docx",
    "path": "D:/Docs/договор.docx",
    "container": null,
    "inner": null,
    "path_host": "d:/docs/договор.docx",
    "format": "docx",
    "source_type": "file",
    "size": 10240,
    "modified_at": 1700000000000,
    "created_at": 1690000000000,
    "indexed_at": 1700000001000,
    "content_date": null,
    "author": "Иванов",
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

`all_results: true` запускает подсчёт совпадений по всей выдаче; прогресс доступен в
`/api/search/sessions/{id}/matches` (`processed`, `total`, `done`).

Связанные маршруты:

| Метод | Путь | Назначение |
|---|---|---|
| POST | `/api/search/refine` | то же тело; уточнение запроса |
| POST | `/api/query/assist` | `{query, hints}` → исправленный запрос и подсказки |
| GET | `/api/search/history` | история запросов |
| DELETE | `/api/search/history` | очистить историю |
| GET | `/api/search/sessions/{id}` | результаты сохранённой сессии |
| GET | `/api/search/sessions/{id}/matches` | прогресс подсчёта совпадений (`processed`, `total`, `done`) |

## Документы

| Метод | Путь |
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

`open`, `reveal` и `folder` выполняются на машине сервера. Для виртуального документа текст
материализуется в `cache/temp/{doc_id}`. `download` возвращает вложение с именем в UTF-8.
`icon` возвращает системную иконку файла для документов верхнего уровня.

`content` возвращает данные предпросмотра: `text`, `chunks`, `html_body`, `source`
(`sqlite` или `index`), `full_text`, `too_large`, `size_limit_mb` и `chars`. Лимит размера
предпросмотра — `ui.preview_max_mb` (по умолчанию 20 МБ).

## OCR

| Метод | Путь | Назначение |
|---|---|---|
| GET | `/api/ocr/status` | доступность Tesseract/PDFium и состояние моделей |
| GET | `/api/ocr/languages?model=best\|fast` | доступные и установленные языки |
| POST | `/api/ocr/languages` | `{languages: ["rus","eng"], model}` → установить модели |
| GET | `/api/ocr/paddle/status` | состояние моделей и рантайма PaddleOCR |
| POST | `/api/ocr/paddle/ensure` | скачать недостающие модели PaddleOCR |

## Экстракторы

| Метод | Путь |
|---|---|
| GET | `/api/extractors` |
| GET | `/api/extractors/{id}/manifest` |
| POST | `/api/extractors/{id}/test` `{path}` |
| POST | `/api/extractors/{id}/enable` |
| POST | `/api/extractors/{id}/disable` |
| GET | `/api/extractors/protocol` |
| GET | `/api/extractors/install-info` |

`test` возвращает статистику извлечения и первые 1200 символов текста.

## Журнал

| Метод | Путь |
|---|---|
| GET | `/api/logs?level=all|info|warn|error&index_id=&limit=` |
| GET | `/api/logs/errors` |
| GET | `/api/logs/export?format=csv|json` |

`limit` по умолчанию 300 для списка и 5000 для JSON-экспорта.

## Данные приложения

| Метод | Путь |
|---|---|
| GET | `/api/data` |
| POST | `/api/data/open` |
| POST | `/api/data/move` `{path}` |

`move` планирует перенос: данные копируются при следующем запуске, затем приложение
переключается на новую папку (`location.txt`). Целевая папка не должна уже содержать
`app.sqlite3`, должна отличаться от текущей и не может находиться внутри неё.

## Файловая система (для выбора папок)

| Метод | Путь |
|---|---|
| GET | `/api/fs/roots` |
| GET | `/api/fs/list?path=…` |
| GET | `/api/fs/validate?path=…` |

## Статические файлы

`GET /` и остальные не-API пути отдают `frontend/dist`. В desktop те же файлы встроены в
исполняемый файл; в dev-режиме интерфейс отдаёт Vite.

