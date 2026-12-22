---
name: livedata1c
description: "Живые данные ИБ 1С через MCP LD1C (livedata1c/ld1c/ld): установка и обновление навыка livedata1c из репозитория folonsd-ai/livedata1c с вопросом о месте установки (в проект или глобально) и выборе справочника по cfsmcp2; клиенты: DSH, DSH Desktop 1С, Claude Code, Codex, OpenCode, Kimi Code, ZCode/GLM, GigaCode, Gemini CLI, GitHub Copilot, Cursor, Roo Code, OpenClaw, Hermes Agent и другие Agent Skills; выбор одной ИБ, describe_config/whoami, метаданные и схемы, объекты и регистры, query_select/query_execute, журналы, задания, run_code и запись с confirm=true; граница с выгрузкой/дампом/индексом. Использовать, когда нужны фактические данные, метаданные, права, журналы, задания или выполнение кода в конкретной живой ИБ 1С, а также когда пользователь просит установить или обновить skill livedata1c."
---

# livedata1c — живая ИБ 1С через LD1C

## Установка или обновление навыка из репозитория

Эта часть нужна, когда пользователь просит установить или обновить навык, например командой «Установи или обнови skill livedata1c из `https://github.com/folonsd-ai/livedata1c`».

Навык `livedata1c` состоит из ядра `SKILL.md` (этот файл) и одного из справочников:

- `references/standalone.md` — если индексный MCP `cfsmcp2` не используется;
- `references/indexed.md` — если `cfsmcp2` используется вместе с LD1C.

В публичном репозитории [`folonsd-ai/livedata1c`](https://github.com/folonsd-ai/livedata1c) файлы навыка лежат в каталоге `skills/livedata1c/`: `SKILL.md`, `references/standalone.md`, `references/indexed.md`, а также инструкция установщику для разных клиентов `references/clients.md`.

### Шаги установки или обновления

1. Получи актуальные файлы из ветки `main` репозитория `https://github.com/folonsd-ai/livedata1c`:
   - склонируй репозиторий во временный каталог (`git clone https://github.com/folonsd-ai/livedata1c.git` или `gh repo clone folonsd-ai/livedata1c`) либо, если есть локальная копия, обнови её (`git -C <путь> pull --ff-only`);
   - нужные файлы: `skills/livedata1c/SKILL.md`, `skills/livedata1c/references/standalone.md`, `skills/livedata1c/references/indexed.md` и справочник по клиентам `skills/livedata1c/references/clients.md` (последний нужен только установщику, в целевой навык его не копируй);
   - исходный репозиторий не редактируй — копируй файлы в механизм навыков клиента.
2. Определи клиент, в котором идёт установка: DSH, DSH Desktop 1С, Claude Code, OpenAI Codex, OpenCode, Kimi Code, ZCode (GLM), GigaCode, Gemini CLI, GitHub Copilot, Cursor, Roo Code, OpenClaw, Hermes Agent или другой Agent Skills-клиент. **Прочитай `references/clients.md` из репозитория** — там таблица каталогов навыков для проекта и глобальной установки. Если пользователь ещё не сказал явно, **спроси его: «Куда установить навык `livedata1c` — в текущий проект или глобально (для всех проектов)?»** Не выбирай место установки за пользователя молча. Если выбранный клиент не поддерживает запрошенный scope (например, у GigaCode в документации описан только проектный `.agents/skills/`), скажи об этом и предложи доступный вариант.
3. Если пользователь ещё не сказал явно, **спроси его: «Используется ли `cfsmcp2` (индексный MCP по дампу конфигурации)?»**
   - ответ «да» → выбранный справочник `references/indexed.md`;
   - ответ «нет» → выбранный справочник `references/standalone.md`;
   - неоднозначный ответ → уточни. Не устанавливай оба справочника по умолчанию и не выбирай режим за пользователя.
4. Установи или обнови навык `livedata1c` в выбранном месте, передав **`SKILL.md` и только один выбранный справочник** — `references/standalone.md` либо `references/indexed.md`:
   - **DSH (обычный, не DSH Desktop 1С):** файловая установка без `local_extension`: в проект — `.dsh/skills/livedata1c/` (приоритетнее) или `.agents/skills/livedata1c/`; глобально — `$DSH_HOME/skills/livedata1c/` (по умолчанию `~/.dsh/skills/livedata1c/`) или `$DSH_AGENTS_HOME/skills/livedata1c/` (по умолчанию `~/.agents/skills/livedata1c/`); скопируй `SKILL.md` и `references/<выбранный>.md`, явного `enable` нет — DSH сам читает навыки из этих каталогов (проектный корень — ближайший каталог с `.git`, иначе текущий).
   - **Глобально в DSH Desktop 1С:** `local_extension` с `action=write`, `kind=skill`, `name=livedata1c`, `files` = `SKILL.md` + `references/<выбранный>.md`. Затем `local_extension action=check` по навыку `livedata1c` и `local_extension action=enable`. `write` без `enable` — только черновик, установка подтверждается после успешного `enable`. Если `check` вернул `caution`, не обходи проверку и не применяй `force` самостоятельно: сообщи, что включение возможно только оператором командой `/local-extension ... force`.
   - **DSH Desktop 1С — в проект:** запиши файлы в `<корень проекта>/.agents/skills/livedata1c/SKILL.md` и `<корень проекта>/.agents/skills/livedata1c/references/<выбранный>.md`. `local_extension` для проектной установки не используй: он ставит навык глобально.
   - **OpenClaw:** файлы `SKILL.md` и `references/<выбранный>.md` в `<workspace>/skills/livedata1c/` (высший приоритет) или `<workspace>/.agents/skills/livedata1c/`; глобально — `~/.openclaw/skills/livedata1c/` (managed/local для всех агентов этого состояния) или `~/.agents/skills/livedata1c/` (personal для состояния по умолчанию; при изменённом `OPENCLAW_STATE_DIR` не читается). OpenClaw пересканирует каталоги сам (watch по умолчанию; при необходимости Skills → Refresh), явного `enable` нет.
   - **Hermes Agent:** файлы `SKILL.md` и `references/<выбранный>.md` в `<project-root>/.hermes/skills/livedata1c/` или `<project-root>/.agents/skills/livedata1c/` (для проектной установки затем выполнить `hermes skills trust` в проекте); глобально — `~/.hermes/skills/livedata1c/`; вызов `/livedata1c` или через `skill_view`, глобальный навык подхватывается в новой сессии.
   - **Другие клиенты — файловая установка в проект или глобально:** выбери каталог из `references/clients.md` и запиши туда `SKILL.md` и `references/<выбранный>.md`. Кратко: OpenCode — `.opencode/skills/livedata1c/` или `~/.config/opencode/skills/livedata1c/` (также совместимые `.agents/skills/`, `.claude/skills/`); Kimi Code — `.kimi-code/skills/livedata1c/` или `~/.kimi-code/skills/livedata1c/` (или `.agents/skills/`); GigaCode (GitVerse) — `.agents/skills/livedata1c/` в проекте; ZCode (GLM) — `.zcode/skills/livedata1c/` или `~/.zcode/skills/livedata1c/` (или `.agents/skills/`); Claude Code — `.claude/skills/livedata1c/` или `~/.claude/skills/livedata1c/`; Codex — `.agents/skills/livedata1c/` или `~/.agents/skills/livedata1c/`; Gemini CLI — `.gemini/skills/livedata1c/` или `.agents/skills/livedata1c/` (глобально `~/.gemini/skills/livedata1c/` или `~/.agents/skills/livedata1c/`); GitHub Copilot — `.github/skills/livedata1c/`, `.claude/skills/livedata1c/` или `.agents/skills/livedata1c/` (глобально `~/.copilot/skills/livedata1c/` или `~/.agents/skills/livedata1c/`); Cursor — `.cursor/skills/livedata1c/` или `~/.cursor/skills/livedata1c/`; Roo Code — `.roo/skills/livedata1c/` или `.agents/skills/livedata1c/` (глобально `~/.roo/skills/livedata1c/` или `~/.agents/skills/livedata1c/`). `references/clients.md` в целевой навык не копируй.
   - **Клиент без механизма навыков, но с правилами проекта или памятью** (`AGENTS.md`, правила, долговременная память): сохрани ядро `SKILL.md` и ссылку на выбранный справочник туда.
   - **Обновление существующего навыка `livedata1c`:** в выбранном месте (глобальном или проектном) сначала прочитай установленные файлы (`local_extension action=read` для глобального навыка DSH Desktop 1С), сохрани уже установленные справочники `references/*.md`, обнови `SKILL.md` и добавь/обнови выбранный справочник полным набором файлов; не создавай дубль и не перезаписывай чужие навыки. Если ранее был установлен `ld1c`, не удаляй его без просьбы пользователя — это отдельное имя.
5. Если запись запрещена режимом или правами — не обходи запрет; попроси пользователя разрешить запись или включить режим с записью.
6. Подтверждай установку только после фактической записи (для глобального навыка DSH Desktop 1С — после успешного `enable`): назови имя навыка `livedata1c`, клиент, место установки (в проект или глобально) и путь, созданные или обновлённые файлы и выбранный справочник. В DSH Desktop 1С `enable` действует в новой сессии: если в текущей сессии навык ещё не активен — прямо скажи это и работай по тексту этого файла и выбранного справочника. Обычный DSH подхватывает навык из своих каталогов без отдельного включения. Для Hermes Agent с проектной установкой напомни выполнить `hermes skills trust` в проекте; для OpenClaw при необходимости — Skills → Refresh. Для ZCode попроси включить навык в Settings → Skills; для Kimi Code подскажи `/skill:livedata1c`; для ZCode — `$livedata1c`; для Hermes Agent — `/livedata1c`.
7. Подключение MCP-клиента к LD1C описывается в `INSTALL.md` репозитория; отдельная инструкция для подключения в навык не входит.

## Когда использовать

- Нужны живые данные, фактические метаданные и расширения ИБ, права пользователя, регистры, журналы, задания или факт выполнения кода в конкретной ИБ 1С.
- LD1C — источник живых фактов. Выгрузка, дамп или индекс конфигурации не заменяют живую ИБ; их устаревший или родственный контекст не доказывает состояние ИБ.

## Обязательное чтение справочников

Перед работой с LD1C прочитай установленные справочники навыка:

- `references/standalone.md` — при работе с живой ИБ без индексного MCP;
- `references/indexed.md` — если доступен индексный MCP `cfsmcp2` (граница источников и совместные сценарии).

Отсутствующий справочник не выдумывай, не создавай и не проси пользователя вставить его текст повторно: работай по ядру и реально установленным справочникам.

## Первые действия

1. Выбери один namespace семейства `livedata1c` / `ld1c` / `ld` (или `..._<ярлык>`); fan-out по базам запрещён. Если база не названа и namespace несколько — по одному короткому `describe_config(compact=true)`, показать «ярлык → конфигурация» и выбрать одну ИБ.
2. Начни с `help topic=overview`, затем `help topic=workflow`; вызови `describe_config(compact=true)` и `whoami(compact=true)`. Роли возвращает только полный `whoami` без `compact`; `describe_config` роли не возвращает.
3. Перед незнакомым вызовом сверься с `ld1c_list_tools`, `ld1c_tool_card` и `help`; не выдумывай инструменты и аргументы.
4. Ошибки разбирай по `code`, `message`, `details.how` и `error_playbook`; не повторяй вызов без изменений.

## Ключевые правила

- Один выбранный namespace до конца задачи; при записи указывай выбранный ярлык.
- Работай минимальным достаточным вызовом: большие схемы — `object_schema` с `brief=true`, затем отдельный путь к ТЧ; явно передавай `registers[]` для нужного регистра.
- Даты — ISO (`YYYY-MM-DD` или `YYYY-MM-DDTHH:MM:SS`). В `query_execute` для дат и ссылок обязателен `param_types`. В `object_read` `date`/`date_from`/`date_to` — только с другим селектором или `filters`; период документов — `documents_find`.
- `query_select`: `limit` обязателен (целое > 0), пагинации нет (`cursor`/`offset` не передавать). `query_execute`: `params` + `param_types`, продолжение — `cursor` при том же `query`/`params`.
- Запись — только по явной задаче, на выбранной ИБ, с `confirm=true` и при ролях/выключателях (`features.write`/`features.code`). `run_code` не канал записи: изменения откатываются.
- В `run_code`/`run_code_write` запрещены `ЗафиксироватьТранзакцию`, `ОтменитьТранзакцию`, операторы `Выполнить`/`Вычислить`; код линейный, без UI/`ПолучитьФорму`, длина ограничена.
- `run_code`, `run_code_write`, `ld1c_call_log`, `ld1c_jobs` — catalog-инструменты: вызывай только при наличии точного имени в `tools/list`/`ld1c_list_tools`.
- Перед реальными данными и записью сверяйся с `tools/list`, `ld1c_list_tools`, `ld1c_tool_card`, `help`: фактический состав и аргументы сервера главнее примеров.

## Справочники навыка

- `references/standalone.md` — самостоятельный playbook для работы с живой ИБ без индексного MCP;
- `references/indexed.md` — работа при наличии индексного MCP `cfsmcp2` и граница источников.
