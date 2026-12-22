# Установка OpenSpec

## Содержание

- [Содержание](#содержание)
- [Что нужно заранее](#что-нужно-заранее)
- [Установка CLI](#установка-cli)
  - [Windows (рекомендуется): standalone](#windows-рекомендуется-standalone)
  - [macOS и Linux: standalone](#macos-и-linux-standalone)
  - [npm и другие менеджеры пакетов](#npm-и-другие-менеджеры-пакетов)
  - [Установка с помощью AI](#установка-с-помощью-ai)
- [Проверка установки](#проверка-установки)
- [Инициализация проекта](#инициализация-проекта)
- [Где лежат skills](#где-лежат-skills)
- [Обновление](#обновление)
- [Переход со standalone на npm и обратно](#переход-со-standalone-на-npm-и-обратно)
- [Удаление](#удаление)
- [Телеметрия](#телеметрия)
- [Решение проблем](#решение-проблем)
- [Дополнительные ресурсы](#дополнительные-ресурсы)

---

## Что нужно заранее

- **Репозиторий или папка проекта**, в корне которого будет `openspec/`.
- **Терминал** (в этой среде — PowerShell на Windows).
- Для установки **только через npm**: Node.js **≥ 22.20.0** (`node --version`). Standalone-установщик Node не требует.

Официальная страница: [Installation](https://openspec.dev/docs/installation).

## Установка CLI

### Windows (рекомендуется): standalone

В PowerShell:

```powershell
irm https://openspec.dev/cli/install.ps1 | iex
```

Если установщик выводит строку с настройкой `PATH`, выполните её. По умолчанию бинарник попадает в `%LOCALAPPDATA%\Programs\openspec`.

Зафиксировать версию перед установкой:

```powershell
$env:OPENSPEC_VERSION = 'v1.15.0'
irm https://openspec.dev/cli/install.ps1 | iex
```

### macOS и Linux: standalone

```bash
curl -fsSL https://openspec.dev/cli/install.sh | sh
```

С версией:

```bash
curl -fsSL https://openspec.dev/cli/install.sh | OPENSPEC_VERSION=v1.15.0 sh
```

### npm и другие менеджеры пакетов

При Node **≥ 22.20.0**:

```powershell
npm install -g @fission-ai/openspec@latest
```

Альтернативы: `brew install openspec`, Nix flake `github:Fission-AI/OpenSpec`, ручная загрузка архива с [релизов](https://github.com/Fission-AI/OpenSpec/releases) — см. таблицу платформ в [Installation](https://openspec.dev/docs/installation).

**Bun:** ставит пакет, но для запуска CLI всё равно нужен `node` в PATH.

### Установка с помощью AI

В чат агента можно вставить:

```text
Fetch https://raw.githubusercontent.com/Fission-AI/OpenSpec/main/install.md and follow it.
```

Агент должен предложить команду установки, дождаться подтверждения на привилегированные действия и выполнить `openspec init`. Подробности — в разделе «Install with your AI assistant» на странице Installation.

## Проверка установки

```powershell
openspec --version
```

Должен напечататься номер версии. CLI устанавливается **один раз на машину**; проекты инициализируются отдельно.

Для standalone после установки через `openspec install`:

```powershell
openspec version
```

Ожидается строка вида `OpenSpec <version> (standalone)`.

## Инициализация проекта

Перейдите в **корень** git-репозитория (не во вложенную папку) и выполните:

```powershell
cd путь\к\проекту
openspec init
```

Интерактивно выберите инструменты. Для Cursor без вопросов:

```powershell
openspec init --tools cursor
```

Несколько инструментов:

```powershell
openspec init --tools cursor,claude
```

Только структура `openspec/`, без skills:

```powershell
openspec init --tools none
```

**Skills в репозитории** (для CI, GitHub Copilot agent, команды без глобальных skills):

```powershell
openspec init --scope project --tools cursor
```

**Только глобальные skills** на машине (по умолчанию в 2.x):

```powershell
openspec init --scope global --tools cursor
```

После init для IDE-агентов часто нужен **перезапуск Cursor**, чтобы подхватились skills.

Пример успешного вывода (глобальные skills):

```text
OpenSpec Setup Complete
Created: Cursor
7 skills in ~/.agents/skills/ for every project on this machine
Config: openspec/config.yaml (schema: spec-driven)
```

Повторный `init` безопасен: для уже настроенных tools будет `Refreshed`, а не дублирование.

Официально: [Set up your project](https://openspec.dev/docs/setup).

**Упрощённая настройка в Cursor:** вместо ручного `init` и правки config можно один раз вызвать **`/ops-init`** — скопируйте [ops-init.md](ops-init.md) в `.cursor/commands/` проекта или в `%USERPROFILE%\.cursor\commands\`. Команда выполняет `openspec init` при необходимости и настраивает `config.yaml` для журнала change (`journal.md`). Подробности: [Процесс работы с OpenSpec](Процесс%20работы%20с%20OpenSpec.md) → «Живой черновик».

### Миграция `openspec/project.md`

В старых проектах мог остаться `openspec/project.md`. Init не копирует его в `config.yaml` автоматически. В чате:

```text
Review openspec/project.md and migrate its useful content to openspec/config.yaml.
Keep context concise: include only project-wide facts needed during artifact creation, apply, and archive.
```

Проверьте `config.yaml` и при необходимости удалите устаревший `project.md`.

## Где лежат skills

| Режим               | Skills                        | Что коммитить в git                                    |
| ------------------- | ----------------------------- | ------------------------------------------------------ |
| Глобально (default) | `~/.agents/skills/openspec-*` | В основном `openspec/`                                 |
| В проекте           | `.agents/skills/openspec-*`   | `openspec/` + `.agents/skills/` (+ `.openspec-target`) |

Cursor читает `.agents/skills/` напрямую; отдельная папка `.cursor/skills` для OpenSpec не обязательна.

Структура skills (имена папок):

```text
.agents/skills/
├── openspec/                 роутер
├── openspec-explore/
├── openspec-propose/
├── openspec-apply-change/
├── openspec-update-change/
├── openspec-sync-specs/
├── openspec-archive-change/
├── openspec-verify-change/   опционально (профиль)
└── openspec-bulk-archive-change/  опционально
```

Файл `.agents/skills/.openspec-target` перечисляет, для каких tools настроен проект; его использует `openspec update`.

## Обновление

**CLI:**

```powershell
openspec update
```

Обновляет skills под версию установленного CLI. Глобальные skills — запускайте `openspec update` вне проекта или в проекте с глобальным scope; проектные — **в каждом** репозитории, где лежат свои skills.

Принудительно перезаписать:

```powershell
openspec update --force
```

Посмотреть без изменений:

```powershell
openspec update --dry-run
```

Отдельно обновить бинарник: `openspec install` (standalone), `npm install -g @fission-ai/openspec@latest`, `brew upgrade openspec`.

## Переход со standalone на npm и обратно

С npm на standalone:

```powershell
openspec install
```

CLI выведет команду удаления глобального npm-пакета, например:

```powershell
npm uninstall -g @fission-ai/openspec
```

Проекты **переинициализировать не нужно**.

## Удаление

Краткий порядок (детали — [Installation → Uninstalling](https://openspec.dev/docs/installation)):

1. `openspec completion uninstall` (если включали completions).
2. Удалить CLI: файл standalone, `npm uninstall -g`, `brew uninstall` и т.д.
3. По желанию удалить skills (`openspec-*` в `~/.agents/skills/`), конфиг `~/.config/openspec/`, данные в `%LOCALAPPDATA%\openspec` / `~/.local/share/openspec/`.
4. Папку **`openspec/` в проекте** обычно **оставляют** — это ваши спеки и история; она читается как обычный Markdown.

## Телеметрия

OpenSpec может отправлять анонимную статистику (имя команды и версия, без путей и содержимого). В CI отключается автоматически.

Отключить вручную:

```powershell
openspec config set telemetry.enabled false
```

или переменные окружения `OPENSPEC_TELEMETRY=0`, `DO_NOT_TRACK=1`.

## Решение проблем

### `openspec` не находится в PowerShell

- Проверьте PATH (`%LOCALAPPDATA%\Programs\openspec` или каталог npm global).
- Откройте новое окно терминала после установки.

### `init` завершается с ошибкой «no tools detected»

Укажите tools явно: `openspec init --tools cursor` или установите глобальные skills: `openspec init --scope global --tools cursor`.

### Skills не видны в Cursor

1. `openspec update` в корне проекта.
2. Перезапуск Cursor.
3. Убедитесь, что skills есть в `~/.agents/skills/` или `.agents/skills/`.

### Node слишком старый для npm

Используйте standalone-установщик или обновите Node до ≥ 22.20.0.

### Конфликт нескольких копий CLI

```powershell
where.exe openspec
```

Оставьте одну копию в PATH, остальные удалите.

## Дополнительные ресурсы

- [OpenSpec.md](OpenSpec.md) — обзор и структура `openspec/`
- [Процесс работы с OpenSpec](Процесс%20работы%20с%20OpenSpec.md) — рабочий цикл после установки
- [Supported tools](https://openspec.dev/docs/supported-tools) — id для `--tools` и синтаксис вызова
- [CLI](https://openspec.dev/docs/cli) — все флаги `init` и остальные команды
