# OpenSpec

## Содержание

- [Содержание](#содержание)
- [Общая информация](#общая-информация)
- [Определение](#определение)
- [Философия](#философия)
- [Зачем OpenSpec](#зачем-openspec)
- [Как устроен проект с OpenSpec](#как-устроен-проект-с-openspec)
- [Артефакты одного изменения](#артефакты-одного-изменения)
- [Формат спецификаций](#формат-спецификаций)
- [Skills и вызов в Cursor](#skills-и-вызов-в-cursor)
- [Профили workflow](#профили-workflow)
- [Настройка под команду](#настройка-под-команду)
- [Stores (beta)](#stores-beta)
- [CLI в двух словах](#cli-в-двух-словах)
- [См. также](#см-также)
- [Применение](#применение)

---

## Общая информация

**Официальный сайт:** [openspec.dev](https://openspec.dev/)  
**Документация:** [openspec.dev/docs](https://openspec.dev/docs/)  
**Репозиторий:** [github.com/Fission-AI/OpenSpec](https://github.com/Fission-AI/OpenSpec)  
**Лицензия:** MIT  
**Пакет CLI:** `@fission-ai/openspec` (npm)

OpenSpec — открытый фреймворк для создания и сопровождения **спецификаций** программного обеспечения. Спеки и планы изменений хранятся в репозитории в виде обычного Markdown; с ними работают и люди, и coding-агенты (Cursor, Claude Code, Codex и десятки других инструментов).

## Определение

OpenSpec добавляет к разработке **лёгкий слой спецификаций**: вы фиксируете, _что_ нужно построить и _как_ это проверить, **до** написания кода (или до масштабного рефакторинга). Требования остаются в файлах проекта, а не только в истории чата; при реализации агент опирается на `proposal.md`, delta-спеки, `design.md` и чеклист `tasks.md`.

Цель формулируется так: **строить правильную вещь и строить её правильно** — согласование с человеком на этапе плана и проверка соответствия реализации спецификации.

## Философия

Подход upstream (смысл без дословного перевода):

- **fluid, not rigid** — можно править артефакты в любой момент, нет жёстких «ворот» между фазами;
- **iterative, not waterfall** — короткие циклы «идея → план → код → архив»;
- **easy, not complex** — минимум церемоний, plain Markdown;
- **brownfield, not only greenfield** — удобен для существующего кода, не только для «с нуля»;
- **от личных репозиториев до команд** — одна модель `openspec/`, при необходимости — отдельный planning-репозиторий ([Stores](https://openspec.dev/docs/stores)).

## Зачем OpenSpec

| Ситуация                        | Что даёт OpenSpec                                            |
| ------------------------------- | ------------------------------------------------------------ |
| Работа только с чатом           | Требования «плывут»; результат непредсказуем                 |
| OpenSpec                        | Общий план и критерии «готово» в файлах; ревью плана до кода |
| Крупные фичи                    | Одна папка change на фичу: зачем, спеки, дизайн, задачи      |
| Несколько репозиториев / команд | Stores: общие спеки и change в отдельном репо (beta)         |

Краткое сравнение с другими подходами (по материалам проекта):

- **[Spec Kit](https://github.com/github/spec-kit)** (GitHub) — глубже и тяжелее, жёстче по фазам; OpenSpec легче и гибче по итерациям.
- **[Kiro](https://kiro.dev)** — привязка к своей IDE и экосистеме; OpenSpec — skills под уже используемые инструменты.
- **Без спеков** — мощные модели, но без зафиксированных требований в репозитории.

## Как устроен проект с OpenSpec

После `openspec init` в корне репозитория появляется каталог `openspec/`:

```text
openspec/
├── config.yaml     настройки проекта и контекст для агента
├── specs/          актуальные спеки системы («как есть сейчас»)
└── changes/        изменения в работе
    └── archive/    завершённые changes (с датой в имени папки)
```

Параллельно CLI ставит **skills** — инструкции workflow для агента:

- **по умолчанию (глобально):** `~/.agents/skills/openspec-*`;
- **в репозитории:** `.agents/skills/openspec-*` (и при необходимости ссылки/копии в папках конкретного инструмента).

В Git обычно коммитят `openspec/`; skills в репозитории — если выбран `--scope project` или нужен hosted Copilot / CI с skills.

Подробнее: [Установка OpenSpec](Установка%20OpenSpec.md), официально — [Set up your project](https://openspec.dev/docs/setup).

## Артефакты одного изменения

Для фичи или задачи создаётся папка, например `openspec/changes/add-rate-limiting/`:

```text
openspec/changes/add-rate-limiting/
├── proposal.md    зачем меняем и что входит в scope
├── specs/         delta-спеки: ADDED / MODIFIED / REMOVED требования
├── design.md      технические решения (если change их требует)
└── tasks.md       чеклист реализации для apply
```

До этапа **Apply** код не обязателен: сначала согласуется план. Прогресс реализации виден по чекбоксам в `tasks.md`, без скрытого состояния в CLI.

## Формат спецификаций

Спеки — **обычный Markdown**. Типичная структура requirement + scenario (схема `spec-driven`):

```markdown
## ADDED Requirements

### Requirement: Theme selection

The app SHALL let users switch between light and dark themes,
defaulting to the system preference.

#### Scenario: User toggles dark mode

- **WHEN** the user clicks the theme toggle
- **THEN** the app switches to dark mode and persists the choice
```

Агент генерирует черновики; человек правит `specs/` и `proposal.md` до кода. После **archive** требования из delta попадают в `openspec/specs/` — единый источник правды о поведении системы.

Детали по delta: [документация OpenSpec](https://openspec.dev/docs/quickstart) (раздел про archive).

## Skills и вызов в Cursor

Workflow оформлены как **skills** (папки с `SKILL.md`). В **Cursor** (`openspec init --tools cursor`) skills читаются из `.agents/skills/` или из глобального `~/.agents/skills/`.

| Назначение                        | Skill (имя)               | Вызов в Cursor             |
| --------------------------------- | ------------------------- | -------------------------- |
| Роутер: «что делать дальше»       | `openspec`                | `/openspec`                |
| Обдумать идею без кода            | `openspec-explore`        | `/openspec-explore`        |
| Создать change и артефакты        | `openspec-propose`        | `/openspec-propose`        |
| Реализовать по `tasks.md`         | `openspec-apply-change`   | `/openspec-apply-change`   |
| Править план change               | `openspec-update-change`  | `/openspec-update-change`  |
| Влить delta в `specs/` без архива | `openspec-sync-specs`     | `/openspec-sync-specs`     |
| Завершить change                  | `openspec-archive-change` | `/openspec-archive-change` |

Можно писать задачу обычным языком («предложи change для rate limiting») — агент подхватит skill. Роутер `/openspec` удобен, если не помните нужный workflow.

Полный список инструментов: [Supported tools](https://openspec.dev/docs/supported-tools).

## Профили workflow

**Профиль** задаёт, какие skills ставятся на машину:

- **`core` (по умолчанию)** — шесть workflow: explore, propose, apply, update, sync, archive + роутер `openspec`;
- **`custom`** — любой набор из двенадцати (включая `verify`, `bulk-archive`, `onboard`, пошаговые `new` / `continue` / `ff`).

Смена набора:

```powershell
openspec config profile
openspec update
```

Описание: [Profiles](https://openspec.dev/docs/profiles).

## Настройка под команду

Основные рычаги (официально — [Customize](https://openspec.dev/docs/customize)):

| Механизм                      | Файл / команда               | Когда использовать                                |
| ----------------------------- | ---------------------------- | ------------------------------------------------- |
| Контекст и правила для агента | `openspec/config.yaml`       | Стек, соглашения, «tasks всегда с e2e»            |
| Lifecycle-действия            | `lifecycle:` в `config.yaml` | Шаг в точке workflow (issue в In Progress и т.п.) |
| Своя схема артефактов         | `openspec schema fork`       | Другие файлы/шаблоны плана                        |
| Пресеты                       | `openspec preset`            | Одинаковая настройка во многих репо               |

Для большинства команд достаточно `config.yaml`; смена структуры артефактов — уже fork схемы.

## Stores (beta)

**Store** — отдельный git-репозиторий с той же структурой `openspec/` (спеки и changes), на который ссылаются кодовые репозитории. Нужен при фичах через несколько репо или когда планирование не должно лежать в прикладном репо.

Мануал серии: [Stores](Stores/Stores.md), [Настройка Stores](Stores/Настройка%20Stores.md), [Процесс работы со Stores](Stores/Процесс%20работы%20со%20Stores.md). Официально: [Stores](https://openspec.dev/docs/stores).

## CLI в двух словах

| Команда                           | Назначение                                                       |
| --------------------------------- | ---------------------------------------------------------------- |
| `openspec init`                   | Инициализация проекта и интеграции с инструментами               |
| `openspec update`                 | Обновить skills под версию CLI                                   |
| `openspec list` / `show` / `view` | Обзор changes и specs                                            |
| `openspec validate`               | Проверка структуры спек и changes                                |
| `openspec archive`                | Архивация change и обновление `specs/` (аналог workflow archive) |

Справочник: [CLI](https://openspec.dev/docs/cli).

## См. также

- [Установка OpenSpec](Установка%20OpenSpec.md) — CLI, `init`, обновление и удаление
- [ops-init.md](ops-init.md) — slash-команда `/ops-init`: init + `config.yaml` с journal (копировать в `.cursor/commands/`)
- [Процесс работы с OpenSpec](Процесс%20работы%20с%20OpenSpec.md) — цикл explore → archive, примеры в чате
- [Stores](Stores/Stores.md) — общий planning-репозиторий для нескольких проектов (beta)
- [Quickstart](https://openspec.dev/docs/quickstart) — первый change от идеи до архива
- [Upgrade to 2.0](https://openspec.dev/docs/upgrade-to-2) — если в проекте остались команды `/opsx:*` из 1.x

## Применение

OpenSpec уместен, когда нужно:

- согласовывать требования с агентом **до** кода;
- вести историю решений в репозитории (archive + `specs/`);
- стабильно проходить один и тот же цикл для фич, рефакторинга и исправлений;
- подключать любимый AI-инструмент через skills без смены IDE.

Типичная точка входа: установка CLI → в проекте **`/ops-init`** (команда [ops-init.md](ops-init.md): `openspec init` + config с journal) → `/openspec-explore` или `/openspec-propose` для первого change.
