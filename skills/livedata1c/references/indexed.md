# LD1C при наличии индексного MCP cfsmcp2

> Справочник навыка `livedata1c` для совместной работы LD1C (живая ИБ) и индексного MCP `cfsmcp2` (дамп конфигурации).

## Главное (запомни в первую очередь)

1. Два источника отвечают на разные вопросы: **`cfsmcp2`** — устройство конфигурации на дампе (метаданные исходников, граф, BSL, формы, отчёты, СКД, использования, вызовы); **LD1C (`livedata1c`)** — живая ИБ (фактические метаданные и расширения этой ИБ, права, данные, регистры, журналы, задания, факт выполнения кода).
2. Сначала выбери источник по типу вопроса. Индекс не подменяет живую ИБ, а живая ИБ не подменяет индекс.
3. Отсутствие объекта в индексе не означает его отсутствия в живой ИБ. Устаревший дамп или родственный контекст — не доказательство состояния живой ИБ. Для живого факта истина LD1C; для исходника — актуальный контекст дампа `cfsmcp2`.
4. У `cfsmcp2` своя инструкция; не пересказывай и не копируй её playbook в работу LD1C. Не перечисляй и не угадывай инструменты `cfsmcp2` в рамках этой инструкции.
5. Работай с **одной выбранной ИБ** LD1C и **одним выбранным контекстом** дампа; fan-out по базам LD1C и по контекстам `cfsmcp2` запрещён.
6. LD1C — единственный источник живых данных. Работай минимальным достаточным вызовом; даты передавай в ISO; в `query_execute` для дат и ссылок обязателен `param_types`.
7. Запись в живую ИБ — только по явной задаче пользователя, на выбранной ИБ, с `confirm=true` и при наличии ролей/выключателей. `run_code` — не канал записи.
8. Перед незнакомым вызовом LD1C сверяйся с `ld1c_list_tools`, `ld1c_tool_card` и `help`; ошибки разбирай по `code`, `message`, `details.how`.

## Два источника и их роли

В работе доступны два разных источника:

- `cfsmcp2` — индексный MCP по дампу конфигурации. К нему обращайся за устройством конфигурации на дампе: метаданные исходников, граф, BSL, формы, отчёты, СКД, использования, вызовы. У `cfsmcp2` есть своя инструкция; этот текст не заменяет её и не пересказывает её playbook.
- LD1C (`livedata1c`) — MCP живых данных конкретной информационной базы 1С. Он работает от имени пользователя ИБ и отвечает на вопрос «что лежит в этой живой ИБ сейчас, что доступно пользователю, как выполнился код и что записано в журналах».

Живые данные, права, фактические метаданные и расширения этой ИБ, регистры, журналы, задания и факт выполнения — только LD1C. Устройство конфигурации на дампе (метаданные исходников, граф, BSL, формы, отчёты, СКД, использования, вызовы) — через `cfsmcp2`.

## Выбор источника и совместные сценарии

1. Сначала выбери источник по типу вопроса. Вопрос «что лежит в живой ИБ / что доступно / что произошло / как выполнилось» → LD1C. Вопрос «как устроена конфигурация на дампе / где исходник / какие вызовы и использования» → `cfsmcp2`.
2. Индекс `cfsmcp2` не подменяет живую ИБ, а живая ИБ не подменяет индекс.
3. Объекты расширений и новые доработки могут отсутствовать в индексе: отсутствие объекта в индексе не означает его отсутствия в живой ИБ. Для живого факта истина LD1C; для исходника — актуальный контекст дампа `cfsmcp2`.
4. Устаревший дамп или родственный контекст другой конфигурации/версии — не доказательство состояния живой ИБ. Если объект отсутствует в индексе, работай с ним через LD1C (`metadata_search`/`object_schema`/`query_execute`/`run_code`).
5. Не дублируй тяжёлый поиск в обоих источниках без необходимости: выбери источник по типу вопроса и при необходимости проверь живой факт в LD1C после работы с индексом.

## LD1C: самостоятельный playbook внутри текста

### Назначение и выбор ИБ

LD1C — MCP живых данных ИБ. Семейство имён namespace: `livedata1c`, `ld1c`, `ld`; для нескольких ИБ — `livedata1c_<ярлык>`, `ld1c_<ярлык>`, `ld_<ярлык>` (допустим дефис). Признак семейства: `query_execute`, `object_read`, `run_code` и отсутствие `vcexecutecode`.

Если пользователь назвал ИБ/ярлык/публикацию/конфигурацию — работай только с этим namespace. Если база не названа и namespace несколько — сделай по одному короткому `describe_config(compact=true)` на каждый, покажи «ярлык → имя конфигурации» и выбери одну ИБ (спроси при существенной развилке). Запрещён fan-out по базам; в отчёте о записи указывай выбранный namespace/ярлык.

### Первые вызовы

1. `help` без темы; начни с `help topic=overview`, затем `help topic=workflow`. Темы: `overview`, `workflow`, `metadata`, `query_select`, `query_execute`, `objects`, `registers`, `logs`, `jobs`, `permissions`, `errors`.
2. `describe_config(compact=true)` и `whoami(compact=true)` — знакомство с базой: имя/версия конфигурации, платформа, `database_variant`, `async_supported`, `features.code`/`features.write`, `error_playbook`, `configuration_admin`. `describe_config` роли не возвращает (в компактном ответе нет и `roles_count`); `whoami(compact=true)` даёт `roles_count` и `extension_roles`, но не массив `roles` — для ролей вызови `whoami` без `compact`. `compact=true` у `describe_config` скрывает полные списки подсистем и расширений, оставляя счётчики (`subsystems_count`, `extensions_count`). Если нужны `extensions[]` — вызови `describe_config`/`whoami` без `compact`; `extensions_check` — поле ответа только при переданном `expect` (имя расширения → версия), без `expect` версии расширений смотри в `extensions[]` полного вызова.
3. `features.code` соответствует константе `LD1C_РазрешитьВыполнениеКода`, `features.write` — `LD1C_РазрешитьИзменениеДанных`; `LD1C_Включен` — отдельный главный выключатель сервиса.
4. Ошибки: `code`, `message`, `details.how`; общий playbook — `describe_config.error_playbook`. `tool_disabled` — выключатель или выключенный catalog-инструмент; нехватка роли — `role_required`/`access_denied`.

### Маршрутизация по задачам LD1C

| Что нужно | Инструмент | Обязательно помнить |
|---|---|---|
| Найти объект метаданных | `metadata_search` | Только читаемые объекты; `include_deprecated=false` скрывает устаревшие |
| Прочитать схему объекта или ТЧ | `object_schema` | Сначала `brief=true`; колонки ТЧ — отдельным путём; `readable` — поле ответа |
| Прочитать объект по ключу | `object_read` | Нужны `path` и хотя бы один селектор: `ref`/`guid`/`code`/`number`/`name` или `filters` |
| Найти документы за период | `documents_find` | `date_from`/`date_to` или сильный ключ `filters.Номер` при `limit ≤ 50` |
| Движения документа | `object_movements` | Явный `registers[]` для нужного регистра |
| Регистры и сводки | `register_balances`, `register_turnovers`, `register_movements`, `register_slice`, `register_facets`, `object_stats`, `period_slice` | Обязательные аргументы — в разделе «Чтение данных» |
| Простой список по отбору | `query_select` | Только основная таблица; `limit` обязателен (целое > 0); `cursor`/`offset` не передавать |
| Произвольный запрос | `query_execute` | `params` + `param_types`; `cursor` при том же `query`/`params` |
| Журналы | `log_calls`, `log_events`, `log_errors` | Это разные хранилища; `offset` есть не у всех |
| Задания | `job_status`, `job_result`, `job_cancel` | Только при `async_supported=true` |
| Код без записи | `run_code` | Линейный BSL, изменения откатываются |
| Запись | `document_write_ops`, `run_code_write` | Только по задаче, `confirm=true`, роли/выключатели |
| Неизвестный инструмент | `ld1c_list_tools`, `ld1c_tool_card`, `help` | Точное имя из списка; схема в карточке |

### Метаданные и схема

- `metadata_search(query, object_type?, include_deprecated?, limit?)`: поиск объектов метаданных (включая константы) среди читаемых. Слова режутся с учётом camelCase, регистра, `ё`→`е`, разделителей; каждое слово должно найти слово имени или синонима; поддерживаются падеж/число и одна опечатка. Ранг: точное имя → начало имени → слова имени → синоним → нечёткое; при равенстве меньше лишних слов; устаревшие (`Удалить*` / «не используется») помечаются `deprecated` и идут ниже, `include_deprecated=false` их скрывает; `limit` 1..200 (по умолчанию 50). В ответе `objects` (`path`, `name`, `synonym`, `type`, `deprecated`, `match`), `count`, `total_matched`, `total_matched_complete`, `truncated`; при пустом результате — `hint` и `suggestions`.
- `object_schema(path, compact?, brief?, search?, tabular_sections?)`: аргументы `path`, `compact`, `brief`, `search`, `tabular_sections`; `readable` — поле ответа, не аргумент. `path` — `<Тип>.<Имя>` или `<Тип>.<Имя>.<ТЧ>` (один уровень ТЧ); `tabular_sections` — фильтр ТЧ корня (только путь из двух сегментов). Для большого объекта начни с `brief=true`: у корня будут реквизиты/измерения/ресурсы в формате `name`, `type`, `readable`, а табличные части — `name` и `column_count` без колонок. `compact=true` убирает синонимы и `predefined`, но не скрывает колонки ТЧ корня; колонки корня скрывает `brief=true`. Колонки нужной ТЧ читай отдельным вызовом с путём `<Тип>.<Имя>.<ТЧ>` (можно с `brief=true`). `search` ищет элементы схемы по имени/синониму по предикату `metadata_search` (не подстрока), возвращает только совпавшие читаемые элементы, эхо `search`, `matched` (пустой результат — успех `matched=0`); `brief`/`compact` сохраняют свой формат. Порядок: сначала `tabular_sections`, затем `search`; на корне `search` ищет ТЧ только по имени/синониму (совпавшая ТЧ +1 к `matched`, колонки не фильтруются и не считаются); корневой `search` не ищет колонки ТЧ — для колонки нужен путь к ТЧ и `search`. Нестроковый `search` — `invalid_params`.
- `metadata_links(path)`: регистры документа, регистраторы регистра, периодичность (`Документ`, `РегистрНакопления`, `РегистрСведений`).
- Порядок навигации: `metadata_search` → `object_schema` (`brief`, затем ТЧ) → чтение данных. Не перебирай полные схемы больших объектов.

### Чтение данных

- `object_read(path, ref|guid|code|number|name|date?, date_from?, date_to?, filters?, fields?, tabular_sections?)`: чтение объекта; нужны `path` и хотя бы один селектор: `ref`/`guid`/`code`/`number`/`name` или `filters` (допустим `path` + `filters` без ключа); селекторы — UUID/`ref`, `guid` (UUID или 32 hex), `code`, `number`, `name`. `date`/`date_from`/`date_to` передавай только вместе с другим селектором или `filters`; период документов ищи через `documents_find`, а не одним `date`/`date_from`/`date_to` в `object_read`. `filters` — реквизиты шапки; один хит — карточка, несколько — `matches`; `ambiguous_reference` — выбери кандидата.
- `object_movements(path, ref|guid|code|number|name|date?, registers[], limit?)`: движения документа; явно передавай `registers[]`, если нужен конкретный регистр; `date` — только с другим ключом.
- `documents_find(path, date_from?, date_to?, posted?, deletion_mark?, filters?, comment_contains?, limit?)`: поиск документов по периоду и/или сильному ключу; без периода — `filters.Номер` при `limit ≤ 50`; `comment_contains` — подстрока реквизита «Комментарий».
- `object_compare(path, refs[], fields?, tabular_sections?, tabular_columns?)`, `object_compare_movements(path, refs[], registers[])` — сравнение 2..5 объектов/движений.
- Регистры: `register_balances` (остатки на дату; обязательные `path`, `date`; `filters`, `resources` по необходимости), `register_turnovers` (обороты за период; обязательные `path`, `date_from`, `date_to`, `group_by`; `filters` дополнительно), `register_movements` (движения за период; обязательные `path`, `date_from`, `date_to`; `filters`, `resources` по необходимости), `register_slice` (`path`, `date`, `mode`, `key`, `filters`), `register_facets` (частоты значений измерения; обязательные `path`, `dimension`; для регистра накопления и периодического регистра сведений также обязательны `date_from`, `date_to`); сводки `object_stats`, `period_slice` (обязательные `date_from`, `date_to` и непустой хотя бы один из `documents[]` и/или `registers[]`); история `versions`, `versioning_status`.
- Не тяни все регистры/все строки, если нужен один объект или период; для остатков/оборотов/движений используй профильный инструмент, а не ручной запрос без необходимости.

### Запросы

- `query_validate(query, params?, param_types?)` — проверка параметров/приведения без выполнения.
- `query_select(table, fields, filters?, order?, limit)`: `table`, `fields`, `filters`, `order`, `limit`; `limit` обязателен: целое больше нуля, иначе `invalid_params`; только основная таблица (без ТЧ/виртуальных таблиц); пагинации нет — `cursor` и `offset` не передавать, продолжение — сузить `fields`/`filters`; операции `eq`, `ne`, `gt`, `ge`, `lt`, `le`, `like`, `in`, `between`, даты ISO `YYYY-MM-DD`.
- `query_execute(query, params?, param_types?, format?, include_refs?, allow_broad?, limit?, cursor?)`: язык запросов 1С; `params` — JSON-объект имени параметров без `&`, значения не конкатенируй в текст; `param_types` обязателен для дат и ссылок (`date`, `date_end`, `number`, `boolean`, `string`, `ref:<ПолноеИмя>`); `format`: `text | json | pdf | xlsx`; `include_refs=true` — UUID ссылки в ячейке; `cursor` — продолжение при том же `query`/`params`; `limit` — потолок строк; широкие запросы к `Остатки`/`ОстаткиИОбороты` без отбора и `ПЕРВЫЕ` — политика `warn | block | off`, при `block` нужен `allow_broad=true`; пустой результат содержит `why_empty`.
- Русские идентификаторы метаданных, не транслит. При `query_error`/`invalid_params` смотри `details.line`, `column`, `token`, `field`, `candidates`, `how`; проверь запрос `query_validate` и схему `object_schema`.

Пример безопасного запроса с датой:

```json
{
  "query": "ВЫБРАТЬ ПЕРВЫЕ 20 Ссылка, Номер, Дата ИЗ Документ.<Имя> ГДЕ Дата >= &Начало УПОРЯДОЧИТЬ ПО Дата УБЫВ",
  "params": {"Начало": "2026-01-01"},
  "param_types": {"Начало": "date"},
  "limit": 20
}
```

### Запись и ограничения

- Запись — только осознанно, на выбранной ИБ, с `confirm=true`: `document_write_ops` (`op = post | undo_post | set_deletion_mark | clear_deletion_mark`, `path`, `refs`) и `run_code_write`.
- Нужны роли `LD1C_ИзменениеДанных`/`LD1C_ВыполнениеКода`, включённые `features.write`/`features.code` (`LD1C_РазрешитьИзменениеДанных`/`LD1C_РазрешитьВыполнениеКода`) и допустимость в безопасном режиме; `confirm` — не граница безопасности, а подтверждение.
- `run_code` — без записи (изменения откатываются), не канал записи; `run_code_write` — запись сохраняется. В обоих запрещены `ЗафиксироватьТранзакцию`, `ОтменитьТранзакцию`, операторы `Выполнить`/`Вычислить` (метод `Запрос.Выполнить()` разрешён); код — линейный BSL на сервере без UI/`ПолучитьФорму`, длина ограничена (`code_too_long`), результат — `Результат`.
- `run_code`, `run_code_write`, `ld1c_call_log`, `ld1c_jobs` — инструменты справочника (`source=catalog`). Вызывай только если точное имя есть в `tools/list`/`ld1c_list_tools`; при отсутствии проверь роли, выключатели, `help`; `tool_disabled` — выключатель или выключенный catalog-инструмент, нехватка роли — `role_required`/`access_denied`.

### Журналы, задания, справка

- `log_calls(limit?, only_errors?, hours?)`: журнал вызовов LD1C, `limit` 1..500 (по умолчанию 50), `only_errors`, `hours`; `offset`/`cursor` у `log_calls` нет.
- `log_errors`/`log_events`: журнал регистрации платформы; `offset` есть у `log_errors`/`log_events`/`versions`/`versioning_status` — это не общее правило всех инструментов.
- `job_status`, `job_result`, `job_cancel`: асинхронные задания при `async_supported=true`; в файловой ИБ `async_supported=false` и `async=true` → `async_not_supported`.
- `help(topic?)`, `ld1c_list_tools`, `ld1c_tool_card(name)`: справка, список доступных инструментов, карточка (описание, `inputSchema`, примеры, роль, выключатели, `mutates`, `confirm_required`). Неизвестное имя инструмента проверяй здесь.

### Типы и ошибки

- JSON: `string`, `number`, `boolean` (`true`/`false`, не `"true"`/`1`), `array`, `object`.
- Даты — ISO `2026-12-31`/`2026-12-31T10:00:00` (не `31.12.2026`); в ответах обычно `XMLСтрока`; `param_types` для дат/ссылок в `query_execute`; `date`/`date_from`/`date_to` в `object_read` — только с другим ключом или `filters` (период документов — `documents_find`); `date` в `object_movements` — только с другим ключом.
- Ссылки — UUID, допустимы 32-hex и полная `e1cib`-ссылка; `object_read` также `code`/`number`/`name`; в `query_execute` — `param_types: ref:<ПолноеИмя>`. Перечисление — имя значения, не синоним.
- Ошибки: `code`, `message`, `details.how`, `error_playbook`; коды `invalid_params`, `access_denied`, `role_required`, `tool_disabled`, `service_disabled`, `confirmation_required`, `query_error`, `query_too_broad`, `reference_not_found`, `ambiguous_reference`, `safe_mode_denied`, `async_not_supported`, `forbidden_construct`, `execution_error`.
- Не подменяй LD1C синтаксической проверкой BSL, ревью кода или поиском по исходникам: это другие профильные инструменты, если они доступны; LD1C отвечает за живую ИБ. Не считай себя суперпользователем — проверь `whoami`.

## Чего не делать

- Не запускай один вызов по всем базам LD1C и не делай fan-out по контекстам `cfsmcp2`; у `cfsmcp2` своя инструкция.
- Не считай отсутствие объекта в индексе `cfsmcp2` отсутствием объекта в живой ИБ.
- Не пересказывай и не копируй playbook `cfsmcp2` в работу LD1C: используй свой источник для своего типа вопросов.
- Не пиши через `run_code`, не вызывай мутирующие инструменты без `confirm=true` и реальной задачи.
- Не используй запрещённые конструкции в коде и не выдумывай инструменты/аргументы: сверяйся с `tools/list`/`ld1c_list_tools`/`ld1c_tool_card`/`help`.

## Актуальность

Фактический состав инструментов и аргументов LD1C сверяй через `tools/list`, `ld1c_list_tools`, `ld1c_tool_card`, `help`. Не полагайся только на примеры этого текста, если сервер вернул другой список или ошибку. У `cfsmcp2` актуальные инструменты и контекст смотри в его собственной инструкции.
