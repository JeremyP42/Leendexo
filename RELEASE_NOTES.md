# Leendexo 2.8.0 — what's new

[English](#english) · [Русский](#русский)

---

## English

### Added

- **Word-level mixed-language OCR for Tesseract (enabled by default).** Tesseract now runs a
  separate recognition pass for every selected language and merges the results word by word, so
  Russian and English words can alternate within one line instead of the whole line being
  recognised in a single "wrong" language.
- **New setting and UI checkbox.** `ocr.mixed_language_words` (default `true`; the legacy key
  `MixedLanguageWords` is also accepted) and the checkbox
  «Распознавать смешанные языки пословно» in **Settings → Indexing → OCR → Tesseract**.
  Unchecking it restores the previous single `rus+eng` pass. PaddleOCR is not affected.
- **Word and line geometry in OCR results.** The merged OCR result now keeps `text`, `words`
  and `lines` with coordinates in image pixels and `confidence` normalized to 0–1. Words are
  matched across recognition passes by overlapping bounding boxes, chosen by confidence with a
  small script bonus (+0.04 for Cyrillic, +0.02 for Latin), and then reassembled into lines.
- **Fault-tolerant language passes.** If one language fails, for example because its
  `*.traineddata` is not installed, the remaining languages still run and their results are
  returned. An error is returned only when every pass fails.
- The new OCR behaviour applies to images (including screenshots), PDF and DjVu scans, and
  Leendexo's automatic PaddleOCR + Tesseract engine selection.

### Fixed

- Single-image Tesseract OCR now enables TSV output with `-c tessedit_create_tsv=1`. The bundled
  `OCR/tessdata` has no `configs/tsv` file, so the previous `tsv` argument produced plain text
  and the TSV parser returned an empty OCR result for images and one-page scans.

---

## Русский

### Добавлено

- **Пословное распознавание смешанных языков в Tesseract (включено по умолчанию).** Tesseract
  теперь выполняет отдельный проход распознавания для каждого выбранного языка и объединяет
  результаты пословно, поэтому русские и английские слова могут чередоваться в одной строке,
  а не распознаваться целиком одним «неправильным» языком.
- **Новая настройка и галочка в интерфейсе.** `ocr.mixed_language_words` (по умолчанию `true`;
  также принимается прежний ключ `MixedLanguageWords`) и галочка
  «Распознавать смешанные языки пословно» в разделе
  **Настройки → Индексирование → OCR → Tesseract**. Если её снять, возвращается прежний
  единый проход `rus+eng`. На PaddleOCR настройка не влияет.
- **Геометрия слов и строк в результате OCR.** Объединённый результат теперь хранит `text`,
  `words` и `lines` с координатами в пикселях изображения и `confidence`, нормализованным в
  диапазон 0–1. Слова сопоставляются между языковыми проходами по перекрытию рамок,
  выбираются по уверенности с небольшой поправкой за алфавит (+0.04 для кириллицы, +0.02 для
  латиницы) и заново собираются в строки.
- **Устойчивость к ошибке отдельного языка.** Если один язык недоступен, например не установлен
  его файл `*.traineddata`, остальные языки всё равно распознаются и их результаты
  возвращаются. Ошибка возвращается только тогда, когда не удался ни один проход.
- Новая логика OCR действует для изображений (включая скриншоты), сканов PDF и DjVu, а также
  автоматического выбора движка PaddleOCR + Tesseract в Leendexo.

### Исправлено

- OCR Tesseract для одиночного изображения теперь включает вывод TSV через
  `-c tessedit_create_tsv=1`. В комплектном `OCR/tessdata` нет файла `configs/tsv`, поэтому
  прежний аргумент `tsv` давал обычный текст, и TSV-парсер возвращал пустой результат OCR для
  изображений и одностраничных сканов.
