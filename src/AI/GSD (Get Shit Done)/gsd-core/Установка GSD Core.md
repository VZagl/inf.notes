# Установка GSD Core

## Содержание

- [Содержание](#содержание)
- [Что нужно заранее](#что-нужно-заранее)
- [Почему нужен установщик](#почему-нужен-установщик)
- [Стандартная установка](#стандартная-установка)
- [Cursor](#cursor)
- [Глобально и локально](#глобально-и-локально)
- [Проверка установки](#проверка-установки)
- [Первый запуск в проекте](#первый-запуск-в-проекте)
- [Обновление](#обновление)
- [Удаление](#удаление)
- [Другие runtime](#другие-runtime)
- [Дополнительные ресурсы](#дополнительные-ресурсы)

---

## Что нужно заранее

- **Node.js 24+** и **npm (Node Package Manager) 10+** (или **npx** — запуск пакета без глобальной установки). Проверка версий:

```powershell
node --version
npm --version
```

```bash
node --version
npm --version
```

- **Терминал** (PowerShell на Windows, bash на Linux).
- **Cursor** (или другой поддерживаемый runtime) — перезапуск после установки, чтобы подхватить новые skills и команды.

Официальный how-to: [Install on your runtime](https://github.com/open-gsd/gsd-core/blob/main/docs/how-to/install-on-your-runtime.md).

## Почему нужен установщик

GSD Core хранит агентов и команды в формате, ориентированном на Claude Code. У каждого runtime — своя схема каталогов, frontmatter и способ вызова. Установщик `@opengsd/gsd-core` **преобразует** артефакты под выбранную среду.

**Не копируйте** файлы из `agents/` или `commands/` репозитория вручную — возможны ошибки валидации и отсутствующие команды.

## Стандартная установка

Интерактивный выбор runtime и области (global/local):

```bash
npx @opengsd/gsd-core@latest
```

Повторный запуск той же команды подходит для переустановки или смены runtime.

## Cursor

Глобально (все проекты на машине):

```bash
npx @opengsd/gsd-core@latest --cursor --global
```

Локально (только текущий репозиторий):

```bash
npx @opengsd/gsd-core@latest --cursor --local
```

**Куда ставится:** каталог `~/.cursor/` (или путь из `CURSOR_CONFIG_DIR`). Появляются skills `~/.cursor/skills/gsd-*/SKILL.md`, агенты и ссылки на правила. Команды доступны через меню `/` в чате Cursor.

**После установки:** полностью перезапустите Cursor. Новые slash-команды (`/gsd-new-project`, `/gsd-progress` и т.д.) обычно не видны до перезапуска.

**Альтернативный каталог конфигурации:**

Linux (bash):

```bash
CURSOR_CONFIG_DIR=~/.cursor-alt npx @opengsd/gsd-core@latest --cursor --global
```

Windows (PowerShell):

```powershell
$env:CURSOR_CONFIG_DIR = "$env:USERPROFILE\.cursor-alt"
npx @opengsd/gsd-core@latest --cursor --global
```

При обновлении GSD может удалить **устаревшие** дубликаты `~/.cursor/commands/gsd-*.md`, если они управлялись манифестом; пользовательские command-файлы, не из манифеста, сохраняются (по описанию upstream).

## Глобально и локально

| Область    | Когда использовать                                      |
| ---------- | ------------------------------------------------------- |
| `--global` | Один набор GSD-команд на всех проектах машины           |
| `--local`  | Своя версия или кастомизация только в одном репозитории |

На одной машине допустимы обе области; при конфликте имён побеждает глобальный skill (upstream предупреждает через `/gsd-health`, код `W028`). Подробнее: [interpret install-shadow warnings](https://github.com/open-gsd/gsd-core/blob/main/docs/how-to/interpret-install-shadow-warnings.md).

## Проверка установки

1. Перезапустите Cursor.
2. В чате агента откройте меню `/` и найдите команды с префиксом `gsd` (например `/gsd-progress`).
3. В проекте с GSD после инициализации выполните `/gsd-health` — ожидается отчёт о состоянии `.planning/`.

Если команд нет:

```bash
npx @opengsd/gsd-core@latest --cursor --local
```

(или `--global`), затем снова перезапустите Cursor. См. также раздел установки в [Восстановление и устранение неполадок](Восстановление%20и%20устранение%20неполадок.md).

## Первый запуск в проекте

Установка GSD **не создаёт** `.planning/` сама по себе. В корне **целевого** git-репозитория в новой сессии агента обычно:

```text
/gsd-new-project      # проект с нуля
/gsd-onboard          # существующая кодовая база
```

Порядок шагов, brownfield-карта (`/gsd-map-codebase`), ingest-docs и workspace — в [Инициализация GSD Core](Инициализация%20GSD%20Core.md). После появления `.planning/` — [Процесс работы с GSD Core](Процесс%20работы%20с%20GSD%20Core.md).

## Обновление

Повторите установщик с нужными флагами:

```bash
npx @opengsd/gsd-core@latest --cursor --global
```

Если локальные правки в файлах GSD были перезаписаны (с версии 1.17+), upstream сохраняет патчи в `gsd-local-patches/`; восстановление:

```text
/gsd-update --reapply
```

Рутинная процедура: [Update GSD](https://github.com/open-gsd/gsd-core/blob/main/docs/how-to/update-gsd.md).

## Удаление

Следуйте [uninstall](https://github.com/open-gsd/gsd-core/blob/main/docs/how-to/uninstall.md) upstream для вашего runtime. Обычно: флаг `--uninstall` у установщика или удаление каталога `gsd-core` под конфигом Cursor плюс skills `gsd-*`.

Каталог **`.planning/` в проекте** при удалении GSD с машины не трогается автоматически — это ваши данные планирования в репозитории.

## Другие runtime

Тот же пакет, другие флаги (примеры):

```bash
npx @opengsd/gsd-core@latest --claude --global
npx @opengsd/gsd-core@latest --codex --global
npx @opengsd/gsd-core@latest --copilot --global
```

Полный список и особенности hooks, plugin-установки Claude Code и установки без Node.js — только в [Install on your runtime](https://github.com/open-gsd/gsd-core/blob/main/docs/how-to/install-on-your-runtime.md).

## Дополнительные ресурсы

- [GSD Core](GSD%20Core.md) — индекс мануалов
- [Инициализация GSD Core](Инициализация%20GSD%20Core.md) — первый запуск в репозитории
- [Команды GSD Core](Команды%20GSD%20Core.md) — справочник slash-команд
- [Восстановление и устранение неполадок](Восстановление%20и%20устранение%20неполадок.md) — сбои установки и прерванный install
