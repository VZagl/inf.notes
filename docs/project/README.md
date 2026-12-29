> Поведение ассистента — [`AGENTS.md`](../../AGENTS.md). Проект-специфика ниже; переносимые правила ссылаются **на разделы этого файла** по якорям, поэтому `id` якорей не менять ([контракт README](../common/project-readme-contract.md)).

# docs/project/

Краткий указатель по этому репозиторию; детали — в связанных файлах `docs/project/`.

## Спецификация

<a id="specification"></a>

Репозиторий — личный сборник структурированных заметок (Markdown), не прикладное приложение с отдельным runtime.

- **Содержимое продукта:** каталог [`src/`](../../src/) — тематические разделы и файлы заметок.
- **Описание репозитория:** [`readme.md`](../../readme.md).
- **Концепция и прогресс:** [product-roadmap.md](product-roadmap.md).
- **Пошаговый план работ:** [implementation-plan.md](implementation-plan.md) (шаги ↔ задачи Memory Bank).

**OpenSpec** в этом репозитории **не используется** (каталога `openspec/` нет). Материалы про OpenSpec в `src/AI/OpenSpec/` — справочные заметки, не нормативные спеки этого repo.

Перед правками заметок по теме читать соседние файлы в том же разделе `src/` и при задаче Memory Bank — актуальные `product-roadmap.md` / `implementation-plan.md`.

## Структура кода

<a id="code-structure"></a>

Прикладное содержимое (то, что считается «продуктом» репозитория):

- [`src/`](../../src/) — заметки и материалы по темам (AI, Git, React, тестирование и т.д.).

Инфраструктура репозитория:

- [`docs/`](../../docs/) — `docs/common/` (переносимые правила), `docs/project/` (этот проект);
- [`memory-bank/`](../../memory-bank/) — артефакты Memory Bank (создаётся при первой задаче `/van`, если каталога ещё нет);
- [`.cursor/`](../../.cursor/) — правила и slash-команды для ассистента.

Артефактов сборки (`dist/`, бандлов, dev-сервера) **нет**.

Подробная карта каталогов — [project-structure.md](project-structure.md).

## Соглашения по коду

<a id="code-conventions"></a>

Основной «код» проекта — **файлы Markdown** в `src/` и `docs/`.

- **Язык текста заметок и документации** — русский, если в самой заметке не задан иной язык (цитаты, оригинальная документация).
- **Разметка** — [markdown-conventions.md](../common/markdown-conventions.md); после существенных правок `.md` — `pnpm run format` (Prettier).
- **Фрагменты кода в заметках** — синтаксис и идентификаторы языка темы; по возможности сохранять английские имена в примерах на TS/JS, как в источнике.
- **Комментарии в примерах кода** — на русском, если комментарий добавляет ассистент.
- **JSDoc** в заметках — только там, где тема статьи этого требует; канон для правок примеров TypeScript/JavaScript — [agent-docstyle-rules.md](../common/agent-docstyle-rules.md).
- **Справка по внешним библиотекам и API** при написании или обновлении заметок — Context7 (см. [AGENTS.md](../../AGENTS.md)), не выдумывать устаревшие API.

Конфиги toolchain в корне (`.prettierrc.cjs`, ESLint) правятся осознанно, в том же стиле, что и в репозитории.

## Зависимости

<a id="dependencies"></a>

- Зависимости и скрипты — [`package.json`](../../package.json).
- Менеджер пакетов — только `pnpm` (проверяется в `preinstall`).

Стек инструментов — [tech-stack.md](tech-stack.md).

## Сборка

<a id="build"></a>

Сборка приложения и prod-артефакты **не используются**.

- **`pnpm run format`** — форматирование файлов репозитория (в т.ч. Markdown) через Prettier.
- **`pnpm run verify:fast`** — быстрая проверка (`lint` / ESLint по конфигурации проекта).
- **После правок** в `src/`, `docs/`, `memory-bank/` и корневых конфигах форматирования ассистент SHOULD выполнить **`pnpm run format`**; при изменении JS-конфигов — также **`pnpm run verify:fast`**.

Подробности — [run-and-build.md](run-and-build.md).

## Тестирование

<a id="testing"></a>

Автоматизированные тесты **не используются** (в `package.json` нет сценария `test`). Правила — [testing-guidelines.md](testing-guidelines.md).

Перед закрытием BUILD (в дополнение к [«Сборка»](#build)):

- выполнить `pnpm run verify:fast`;
- вручную просмотреть изменённые `.md` (ссылки, callouts, превью разметки).

## Деплой

<a id="deploy"></a>

Автоматический деплой, стенд для проверки и ветка `build` в этом проекте **не используются**: GitHub Actions workflow в репозитории нет, push в `main` ничего не запускает. Команда `/git-merge-to-build` для этого repo не применяется.

## Релиз и версия

<a id="release"></a>

Используется SemVer и журнал изменений:

- источник версии и правила синхронизации — раздел **«Версия продукта»** в [project-structure.md](project-structure.md);
- `CHANGELOG.md` в корне (создаётся при первом `/release-prepare` или `/close-task`, если файла ещё нет);
- подготовка релиза — slash-команда `/release-prepare` (`.cursor/commands/release-prepare.md`).

В репозитории сейчас базовая линия — ветка **`main`** (отдельная `develop` может отсутствовать); перед релизом следовать алгоритму команды и при несовпадении ветки — согласовать с пользователем.

## Git и workflow

<a id="workflow"></a>

Планирование и трекинг задач — **Memory Bank**, не OpenSpec. Общие правила ветвления — [git-workflow.md](../common/git-workflow.md).

1. **Постановка:** задача из [implementation-plan.md](implementation-plan.md) / backlog → `/van` (создание или дополнение `memory-bank/`, feature-ветка — [memory-bank-usage.md → Git-ветка](../common/memory-bank-usage.md#git-branch)).
2. **Ветка:** `feat/<task_id>`, `fix/<task_id>` или `chore/<task_id>` от **`main`** (ветки `develop` нет — fallback по git-workflow).
3. **Цикл:** по уровню задачи — PLAN → [CREATIVE] → BUILD → REFLECT → [ARCHIVE] → `/close-task` (см. [implementation-plan.md](implementation-plan.md)).
4. **Коммиты:** `/git-commit` по [git-commit-description.md](../common/git-commit-description.md).
5. **Merge:** `/git-merge-to` (feature → `main`, при появлении `develop` — по [git-workflow.md](../common/git-workflow.md)).

Команда **`/git-feature-branch`** (ветка под OpenSpec change) в этом проекте **не используется**. Отдельный скрипт создания feature-ветки **не используется** — ветка создаётся в рамках `/van` командами `git`.

## Memory Bank

<a id="memory-bank"></a>

Memory Bank **используется** для задач по развитию репозитория (новые разделы заметок, инфраструктура docs, правила `.cursor/` и т.п.).

- Каталог: [`memory-bank/`](../../memory-bank/) (ядро и файлы задач — по [memory-bank-usage.md](../common/memory-bank-usage.md)).
- Slash-команды: `/van`, `/plan`, `/creative`, `/build`, `/reflect`, `/archive`, `/close-task` — файлы в [`.cursor/commands/`](../../.cursor/commands/).
- Плановые документы проекта синхронизируются с задачами по правилам Memory Bank ([plan-docs-sync](../common/memory-bank-usage.md#plan-docs-sync)): [product-roadmap.md](product-roadmap.md), [implementation-plan.md](implementation-plan.md).

Мелкие правки одной заметки без постановки задачи можно делать без полного цикла Memory Bank — по согласованию с пользователем.
