# Расширения GSD Pi

## Содержание

- [Содержание](#содержание)
- [Введение](#введение)
- [Skills](#skills)
- [Project commands и tools](#project-commands-и-tools)
- [MCP-серверы](#mcp-серверы)
- [Импорт из Claude marketplace](#импорт-из-claude-marketplace)
- [Hooks](#hooks)
- [Subagents и параллельность](#subagents-и-параллельность)
- [Дополнительные ресурсы](#дополнительные-ресурсы)

---

## Введение

Документ про **расширяемость** GSD Pi: skills, команды проекта, MCP (Model Context Protocol — протокол подключения внешних инструментов к агенту) и связанные механизмы. Базовый workflow — [Процесс работы с GSD Pi](Процесс%20работы%20с%20GSD%20Pi.md). Конфигурация путей и prefs — [Конфигурация GSD Pi](Конфигурация%20GSD%20Pi.md).

## Skills

Skills — переиспользуемые инструкции и готовые цепочки шагов, которые GSD подмешивает в контекст агента по правилам discovery (не путать с workflow GSD Pi).

- Обнаружение и предложения: настройка `skill_discovery` в `PREFERENCES.md` (`suggest`, always и др.).
- Здоровье и статистика: `/gsd skill-health`, `/gsd skill-health <name>`.
- При инициализации проекта: `/gsd init` → пункт установки skills.

Upstream: [skills.md](https://github.com/open-gsd/gsd-pi/blob/main/docs/user-docs/skills.md).

Bundled skills идут с пакетом; кастомные — в каталогах, которые GSD резолвит из global и project scope (см. `/gsd prefs status`).

## Project commands и tools

Репозиторий может поставлять **project commands** (slash-команды), **tools** и **UI integrations**, зарегистрированные как расширения GSD. Они дополняют встроенные `/gsd …`, не заменяя ядро workflow.

Точные пути и формат зависят от версии; ориентир — `src/resources/extensions/` в [репозитории gsd-pi](https://github.com/open-gsd/gsd-pi) и developer docs upstream.

## MCP-серверы

GSD подключает внешние MCP для API, внутренних сервисов и браузера.

Управление в сессии:

```text
/gsd mcp status
/gsd mcp discover
/gsd mcp init
```

`mcp init` для проекта с `.gsd/` может записать в `.mcp.json` серверы workflow и `gsd-browser`, чтобы Claude Code или другие клиенты видели GSD toolset.

Конфигурация читается из project-local файлов (пути перечислены в [configuration.md — MCP Servers](https://github.com/open-gsd/gsd-pi/blob/main/docs/user-docs/configuration.md) upstream).

Встроенные Pi-провайдеры получают канонические `browser_*` tools от GSD; для веб-задач предпочитается `@opengsd/gsd-browser` с fallback на Playwright ([Конфигурация GSD Pi](Конфигурация%20GSD%20Pi.md) — `GSD_BROWSER_ENGINE`).

## Импорт из Claude marketplace

```text
/gsd prefs import-claude
/gsd prefs import-claude project
```

Импортирует плагины и skills из Claude marketplace как namespaced компоненты GSD (global или project).

## Hooks

Пост-обработчики и pre-dispatch hooks настраиваются в предпочтениях; просмотр и ручной запуск:

```text
/gsd hooks
/gsd run-hook
```

## Subagents и параллельность

Для изолированных подзадач и нескольких milestones с отдельными worktree см. upstream:

- [subagents.md](https://github.com/open-gsd/gsd-pi/blob/main/docs/user-docs/subagents.md)
- [parallel-orchestration.md](https://github.com/open-gsd/gsd-pi/blob/main/docs/user-docs/parallel-orchestration.md)

Координация параллельных worker — только **на одной машине** ([Режим Auto в GSD Pi](Режим%20Auto%20в%20GSD%20Pi.md)).

## Дополнительные ресурсы

- [Extensions в README](https://github.com/open-gsd/gsd-pi/blob/main/README.md) upstream
- [Команды GSD Pi](Команды%20GSD%20Pi.md)
- [Индекс GSD Pi](GSD%20Pi.md)
