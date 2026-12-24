# ТЗ: утилита `libhealth-json` — генератор JSON для библиотек Altium

Временная утилита. Живёт в этом форке, потому что здесь уже есть проверенный
парсер `.PcbLib`/`.SchLib` (`altium_designer_mcp::altium`). LibHealth (Python,
MIT) вызывает её как подпроцесс; лицензия крейта (GPL-3.0-or-later) остаётся
здесь, граница чистая.

Позже будет заменена на Python-реализацию в LibHealth; контракт JSON от этого
не меняется (см. `docs/json-contract-fields.md` в репозитории LibHealth).

## Что делает

Обходит дерево библиотеки и для каждого `.PcbLib`/`.SchLib` пишет зеркальный
JSON по детерминированному контракту:

```
Footprints/Capacitors/VISHAY_....PcbLib  ->  json/Footprints/Capacitors/VISHAY_....json
Symbols/....SchLib                       ->  json/Symbols/....json
```

Расширение исходника заменяется на `.json`. JSON рядом с бинарниками не
кладётся — только в дереве `json/`.

## Команды

```
libhealth-json export --root <корень библиотеки> [--only-changed]
libhealth-json check  --root <корень библиотеки>
libhealth-json update --root <корень библиотеки>
```

- `export` — сгенерировать всё дерево `json/`; `--only-changed` пишет только
  отличающиеся от диска (остальные не трогает).
- `check` — сгенерировать в памяти и сравнить с диском; напечатать список
  несовпадающих файлов (и лишних JSON без бинарника); exit code ≠ 0 при
  расхождении. Ловит рассинхрон в CI/pre-commit.
- `update` — перегенерировать изменённые/все и **удалить осиротевшие** JSON
  (бинарник удалён → JSON удаляется), сообщить об удалённых.

## Контракт JSON (обязателен)

Источник истины — `docs/json-contract-fields.md` в LibHealth. Кратко:

- **Включаем** всё, что влияет на поведение/производство/вид компонента:
  геометрию, слои, пады (включая `stack_mode`, `per_layer_*`, отверстие,
  допуски, маски, терморельеф, `flags`), текст, регионы, тела, параметры,
  `primitive_order`, профиль модели.
- **Исключаем**: `raw_*` (base64 сырых хвостов), `guid`, `unique_id`,
  `identity_guid*`, `net_index`/`polygon_index`/`component_index`,
  `storage_name`, `source_library_name`, `target_file_name`,
  `param_key_order`, `carried_streams`, `extra_streams`, `mil_values_as_read`,
  `image_data`, `embedded_models[].data`.
- **3D-модели**: массив `models_3d[]` на уровне футпринта:
  `{ id, name, embedded, size_bytes, sha256, altium_checksum }`, где `sha256`
  — от **распакованных** байтов (`EmbeddedModel.data`), `size_bytes` —
  длина распакованных байтов, `altium_checksum` — `CHECKSUM` из
  `index_params`. В каждом теле — `model_id` + собственные трансформы
  (`model_2d`, `model_3d`). Модель может встречаться в нескольких телах и
  нескольких футпринтах; массив это отражает.
- Верхний уровень файла: `schema_version`, `units: "mm"`, `component_count`,
  `footprints` (для PcbLib) или `symbols` (для SchLib). Без `filepath`,
  `status`, `format`, `embedded_models`.
- Координаты — мм (как отдаёт парсер), стабильный формат float.

## Детерминизм

- Сортировка ключей объектов (serde_json по умолчанию — `BTreeMap`; не
  включать `preserve_order`).
- Никаких абсолютных путей, меток времени, имён машин.
- Повторный экспорт неизменившегося файла — **байт-в-байт** тот же файл.
- Одинаковые входы дают одинаковый порядок примитивов и записей.

## Реализация

- Новый бинарник: `src/bin/libhealth-json.rs` (+ при необходимости явный
  `[[bin]]` в `Cargo.toml`). Использует `altium_designer_mcp::altium::{PcbLib,
  SchLib}` и их `serde`-сериализацию; фильтрация полей — по ключам (denylist),
  чтобы новые поля контракта не терялись молча.
- SHA-256: либо крейт `sha2` (уже в кэше), либо встроенная реализация —
  чтобы не менять `Cargo.lock` без нужды.
- Не менять существующее поведение MCP-сервера; существующие тесты/сборка
  должны остаться зелёными.

## Тесты

- `cargo test` на фикстурах (`.PcbLib` с 3D-моделью, с несколькими моделями,
  `.SchLib`).
- Идемпотентность: export → export байт-в-байт.
- `check` ловит расхождение; `update` удаляет сироту.
- Контракт-тест: эталонный JSON из LibHealth совпадает с выводом утилиты.
