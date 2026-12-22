# Установка навыка `livedata1c` в разных ИИ-клиентах

Этот файл — инструкция для агента, который устанавливает или обновляет навык `livedata1c` из репозитория [`folonsd-ai/livedata1c`](https://github.com/folonsd-ai/livedata1c) в конкретном клиенте. В устанавливаемый навык копировать `clients.md` не нужно: это только справочник по установке.

## Общие правила

1. Спроси пользователя, если он не сказал явно: **куда установить навык — в текущий проект или глобально** (для всех проектов). Не выбирай место за пользователя молча.
2. Спроси пользователя, если он не сказал явно: **используется ли `cfsmcp2`** (индексный MCP по дампу конфигурации). Если да — выбранный справочник `references/indexed.md`, если нет — `references/standalone.md`. Устанавливается `SKILL.md` + **один** выбранный справочник.
3. Определи клиент: DSH, DSH Desktop 1С, Claude Code, Codex, OpenCode, Kimi Code, ZCode (GLM), GigaCode, Gemini CLI, GitHub Copilot, Cursor, Roo Code, OpenClaw, Hermes Agent или другой клиент с поддержкой Agent Skills.
4. Для файловых клиентов создай каталог `livedata1c/` в подходящем каталоге навыков и скопируй туда `SKILL.md` и `references/<выбранный>.md`. Имя каталога — `livedata1c`, поле `name` во frontmatter уже равно `livedata1c`.
5. При обновлении существующего навыка в выбранном месте сохрани уже установленные справочники `references/*.md`, обнови `SKILL.md` и выбранный справочник; дубль не создавай, чужие навыки не перезаписывай.
6. Если клиент поддерживает навыки, но его каталога нет в таблице ниже или он отличается в вашей версии — сверься с его актуальной документацией. Универсальный каталог `.agents/skills/livedata1c/` поддерживают многие Agent Skills-клиенты (в проекте; у части клиентов также глобально `~/.agents/skills/livedata1c/`).

## Таблица клиентов

| Клиент | В проект | Глобально | Вызов и примечания |
|---|---|---|---|
| **DSH** (обычный, не DSH Desktop 1С) | `.dsh/skills/livedata1c/` (приоритетнее) или `.agents/skills/livedata1c/` | `$DSH_HOME/skills/livedata1c/` (по умолчанию `~/.dsh/skills/livedata1c/`) или `$DSH_AGENTS_HOME/skills/livedata1c/` (по умолчанию `~/.agents/skills/livedata1c/`) | Файловая установка без `local_extension`: `SKILL.md` + выбранный справочник; каталог-бандл `livedata1c/` (или плоский файл `livedata1c.md`). Явного `enable` нет; модель вызывает навык по имени `livedata1c` или автоматически. Проектный корень — ближайший каталог с `.git` (иначе текущий каталог); `.dsh/skills` приоритетнее `.agents/skills`, перед пользовательскими каталогами. Нужны `name` и `description` во frontmatter |
| **DSH Desktop 1С** | `.agents/skills/livedata1c/` в корне проекта | `local_extension`: `action=write`, `kind=skill`, `name=livedata1c`, `files` = `SKILL.md` + выбранный справочник; затем `action=check` и `action=enable` | `enable` действует в новой сессии; при `check=caution` включение только оператором через `/local-extension ... force`. Для проектной установки `local_extension` не используется |
| **OpenCode** | `.opencode/skills/livedata1c/` (также читает `.claude/skills/` и `.agents/skills/`) | `~/.config/opencode/skills/livedata1c/` (также `~/.claude/skills/`, `~/.agents/skills/`) | ID навыка = имя каталога `livedata1c`; модель вызывает его инструментом `skill` или автоматически; можно подключить как `@livedata1c`. Проектный каталог приоритетнее глобального |
| **Kimi Code** | `.kimi-code/skills/livedata1c/` или `.agents/skills/livedata1c/` | `~/.kimi-code/skills/livedata1c/` (или `$KIMI_CODE_HOME/skills/livedata1c/`) либо `~/.agents/skills/livedata1c/` | Во frontmatter обязательны `name` и `description` (у нас есть). Вызов: `/skill:livedata1c` или автоматически по описанию |
| **GigaCode (GitVerse)** | `.agents/skills/livedata1c/` в репозитории | В документации глобальный каталог не описан — используйте установку в проект | Навыки репозитория подхватываются автоматически в ИИ-сессиях, у GigaCode-разработчика и в AI workflow-сценариях. В чате GigaCode-ассистента на сайте собственные навыки репозитория не применяются |
| **ZCode (GLM от Z.ai)** | `.zcode/skills/livedata1c/` или `.agents/skills/livedata1c/` | `~/.zcode/skills/livedata1c/` или `~/.agents/skills/livedata1c/` | Включите навык в **Settings → Skills** (Refresh, если добавлен вручную); вызов `$livedata1c` или автоматически. Требования: `name` только строчные латинские буквы, цифры и дефис (у нас `livedata1c`); `description` не длиннее 1024 символов. Умеет импортировать навыки других клиентов через **Settings → Skills → Import** |
| **Claude Code** | `.claude/skills/livedata1c/` | `~/.claude/skills/livedata1c/` | Вызов `/livedata1c` или автоматически по описанию. Поддерживает `SKILL.md` с `name`/`description` |
| **OpenAI Codex** | `.agents/skills/livedata1c/` | `~/.agents/skills/livedata1c/` | Codex читает навыки из `.agents/skills`; вызов автоматически по описанию |
| **Gemini CLI** | `.gemini/skills/livedata1c/` или `.agents/skills/livedata1c/` | `~/.gemini/skills/livedata1c/` или `~/.agents/skills/livedata1c/` | Просмотр — `/skills list`, вызов — автоматически по описанию. В пределах одного уровня `.agents/skills/` имеет приоритет над `.gemini/skills/` |
| **GitHub Copilot** (VS Code, Copilot CLI, coding agent) | `.github/skills/livedata1c/`, `.claude/skills/livedata1c/` или `.agents/skills/livedata1c/` | `~/.copilot/skills/livedata1c/` или `~/.agents/skills/livedata1c/` | Конкретные поверхности могут поддерживать не все каталоги — сверяйтесь с версией клиента; формат `SKILL.md` стандартный |
| **Cursor** | `.cursor/skills/livedata1c/` | `~/.cursor/skills/livedata1c/` | Навык подхватывается из `.cursor/skills`; активируется по описанию |
| **Roo Code** | `.roo/skills/livedata1c/` или `.agents/skills/livedata1c/` | `~/.roo/skills/livedata1c/` или `~/.agents/skills/livedata1c/` | `name` во frontmatter должен точно совпадать с именем каталога (`livedata1c`); `description` 1–1024 символа; загружается автоматически. Есть варианты `skills-{mode}` для конкретных режимов |
| **OpenClaw** | `<workspace>/skills/livedata1c/` (высший приоритет) или `<workspace>/.agents/skills/livedata1c/` | `~/.openclaw/skills/livedata1c/` (`<state-dir>/skills`, managed/local для всех агентов этого состояния) или `~/.agents/skills/livedata1c/` (personal для состояния по умолчанию; не читается, если `OPENCLAW_STATE_DIR` изменён) | Формат Agent Skills: каталог `livedata1c/` с `SKILL.md` + выбранным справочником; имя и слэш-команда берутся из `name`. Явного `enable` нет: OpenClaw пересканирует каталоги (watch по умолчанию; при необходимости **Skills → Refresh** или перезапуск Gateway). Вызов — `$livedata1c`, через picker или `/skill livedata1c`. `openclaw skills install`/`--global` тоже есть, но им нужен `SKILL.md` в корне устанавливаемого каталога — для выбранного одного справочника проще скопировать файлы вручную |
| **Hermes Agent** (Nous Research) | `<project-root>/.hermes/skills/livedata1c/` или `<project-root>/.agents/skills/livedata1c/` | `~/.hermes/skills/livedata1c/` (основной каталог; допустим подкаталог категории, например `~/.hermes/skills/1c/livedata1c/`) или внешний каталог через `skills.external_dirs` в `~/.hermes/config.yaml` | Формат Agent Skills (`name`, `description`). Проектные навыки не загружаются автоматически из чужого репозитория: выполните `hermes skills trust` в проекте (или `hermes skills trust <путь>`). Глобальные навыки подхватываются в новой сессии (или `/reset` / установка с `--now`); вызов — `/livedata1c` или через `skill_view`. `hermes skills install <URL>` умеет ставить `SKILL.md` по HTTP(S)-URL, но для выбора только одного справочника надёжнее скопировать файлы вручную |

## GLM: важно различать модель и клиент

GLM — это семейство моделей Z.ai; отдельного «каталога навыков GLM» нет. Навык ставится в **клиент**, через который вы работаете с GLM:

- **ZCode** (родной клиент Z.ai) — каталоги `.zcode/skills/` и `~/.zcode/skills/`, см. строку таблицы;
- **Claude Code, Codex, OpenCode, Cursor, Cline, Roo Code, Kilo Code, Crush, Goose** и другие клиенты из списка GLM Coding Plan — используйте каталог навыков конкретного клиента из таблицы выше или его документации. Универсальный вариант для совместимых клиентов — `.agents/skills/livedata1c/` в проекте;
- если выбранный клиент GLM Coding Plan не поддерживает `SKILL.md`, сохраните инструкцию в его файл правил/памяти (`AGENTS.md` или аналог) и укажите, что навык установлен в режиме правил.

## Другие клиенты

- **Другие клиенты с Agent Skills** (Cline, Kilo Code, Qwen Code, Windsurf, TRAE, Qoder, Droid, Crush, Goose и т. п.): проверьте актуальную документацию клиента; если он поддерживает стандарт Agent Skills, подойдёт папка `livedata1c/` с `SKILL.md` и `references/<выбранный>.md` в его каталоге навыков. Не угадывайте путь — если каталог не подтверждён, используйте проектный `.agents/skills/livedata1c/`, когда клиент его поддерживает, или файл правил.
- **Клиент без механизма навыков, но с правилами проекта или памятью** (`AGENTS.md`, правила проекта, долговременная память): сохраните туда ядро `SKILL.md` и ссылку на выбранный справочник; при обновлении сохраните остальные справочники, если они уже установлены.
- **После установки** попросите пользователя начать новую сессию/перечитать каталог навыков (в разных клиентах это происходит по-разному) и проверьте, что навык `livedata1c` виден в списке навыков клиента.

## Источники (документация клиентов)

- OpenCode — <https://opencode.ai/docs/skills/>
- Kimi Code — <https://github.com/MoonshotAI/kimi-code/blob/main/docs/en/customization/skills.md>
- GigaCode (GitVerse) — <https://gitverse.ru/docs/ai/ai-development/skills>
- ZCode (GLM) — <https://zcode.z.ai/en/docs/skill>
- GLM Coding Plan: поддерживаемые инструменты — <https://docs.z.ai/devpack/tool/others>
- Claude Code — <https://code.claude.com/docs/en/skills>
- OpenAI Codex — <https://developers.openai.com/codex/skills>
- Gemini CLI — <https://github.com/google-gemini/gemini-cli/blob/main/docs/cli/skills.md>
- GitHub Copilot — <https://docs.github.com/en/copilot/concepts/customizations/agent-skills>
- Cursor — <https://cursor.com/docs/context/skills>
- Roo Code — <https://roocodeinc.github.io/Roo-Code/features/skills/>
- DSH — документация установленной версии DSH: `docs/subsystems/skills.md` и README пакета `@deepseek-ai/dsh-skill-filesystem` (корни `.dsh/skills`, `.agents/skills`, `$DSH_HOME/skills`, `$DSH_AGENTS_HOME/skills`)
- OpenClaw — <https://docs.openclaw.ai/tools/skills>
- Hermes Agent — <https://github.com/NousResearch/hermes-agent/blob/main/apps/docs/content/en/user-guide/features/skills.md> и <https://github.com/NousResearch/hermes-agent/blob/main/apps/docs/content/en/guides/work-with-skills.md>
- Открытый стандарт Agent Skills — <https://agentskills.io/specification>
