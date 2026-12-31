# Команды GSD Core

## Содержание

- [Содержание](#содержание)
- [Введение](#введение)
- [Как вызывать команды](#как-вызывать-команды)
- [Старт проекта](#старт-проекта)
- [Цикл фазы](#цикл-фазы)
- [Milestone и фазы в roadmap](#milestone-и-фазы-в-roadmap)
- [Навигация и сессия](#навигация-и-сессия)
- [Быстрые задачи и отладка](#быстрые-задачи-и-отладка)
- [Настройка и диагностика](#настройка-и-диагностика)
- [Дополнительные ресурсы](#дополнительные-ресурсы)

---

## Введение

Справочник по **slash-командам** GSD Core в сессии агента (Cursor: меню `/`). Установка команд — [Установка GSD Core](Установка%20GSD%20Core.md). **Когда** вызывать шаги цикла — [Процесс работы с GSD Core](Процесс%20работы%20с%20GSD%20Core.md).

Полный перечень флагов и edge cases — [COMMANDS.md](https://github.com/open-gsd/gsd-core/blob/main/docs/COMMANDS.md) upstream (англ., большой объём).

## Как вызывать команды

- В чате агента введите `/` и имя skill/command, например `/gsd-plan-phase 1`.
- Номер фазы — как в `ROADMAP.md` (`1`, `2`, при вставках возможны `3.1` и т.д.).
- В **Claude Code plugin** namespace может быть `/gsd-core:gsd-plan-phase` вместо `/gsd-plan-phase` — зависит от способа установки (npm vs plugin).

## Старт проекта

| Команда                           | Назначение                                                                                                    |
| --------------------------------- | ------------------------------------------------------------------------------------------------------------- |
| `/gsd-new-project`                | Проект с нуля (**greenfield**): `PROJECT.md`, roadmap, `.planning/`                                           |
| `/gsd-new-project --auto @prd.md` | Автоизвлечение из **PRD (product requirements document)** — документа с требованиями к продукту               |
| `/gsd-onboard`                    | Существующий репозиторий (**brownfield** — уже есть код): карта кода, roadmap                                 |
| `/gsd-onboard --fast`             | Облегчённое картирование, затем дозавершение карты                                                            |
| `/gsd-map-codebase`               | Обновить/создать карту в `.planning/codebase/` (полный режим или `--fast`; опционально область, напр. `auth`) |
| `/gsd-ingest-docs`                | Создать с нуля или слить с существующим `.planning/` из PRD, ADR, SPEC в репозитории                          |
| `/gsd-workspace`                  | Отдельное окружение для нескольких репозиториев (список репозиториев, **worktree** — изолированная копия Git) |

Когда вызывать команды старта и в каком порядке — [Инициализация GSD Core](Инициализация%20GSD%20Core.md).

## Цикл фазы

| Команда                               | Шаг цикла                                                         |
| ------------------------------------- | ----------------------------------------------------------------- |
| `/gsd-discuss-phase <N>`              | Discuss → `CONTEXT.md`                                            |
| `/gsd-spec-phase <N>`                 | Уточнение спеки и граничных случаев (опционально)                 |
| `/gsd-ui-phase <N>`                   | UI design → `UI-SPEC.md`                                          |
| `/gsd-plan-phase <N>`                 | Plan: research + планы + plan-check                               |
| `/gsd-plan-phase <N> --skip-research` | Plan без research (знакомый домен)                                |
| `/gsd-execute-phase <N>`              | Execute по волнам                                                 |
| `/gsd-execute-phase <N> --wave <W>`   | Только одна волна                                                 |
| `/gsd-verify-work <N>`                | Верификация / UAT (user acceptance testing — приёмочная проверка) |
| `/gsd-ui-review <N>`                  | Визуальный аудит по UI-SPEC                                       |
| `/gsd-ship <N>`                       | PR и архивация фазы                                               |
| `/gsd-ship <N> --draft`               | PR как черновик                                                   |

Смысл шагов — [Процесс работы с GSD Core](Процесс%20работы%20с%20GSD%20Core.md).

Частые флаги Discuss/Plan:

```text
/gsd-discuss-phase 3 --assumptions    # показать допущения до планирования
/gsd-plan-phase 1 --mvp               # вертикальные срезы
/gsd-plan-phase --research-phase 4    # только research для фазы 4
```

## Milestone и фазы в roadmap

| Команда                            | Назначение                                 |
| ---------------------------------- | ------------------------------------------ |
| `/gsd-complete-milestone [версия]` | Закрыть milestone, архив в `MILESTONES.md` |
| `/gsd-new-milestone "название"`    | Начать новый milestone                     |
| `/gsd-milestone-summary`           | Сводка по текущему или named milestone     |
| `/gsd-phase "описание"`            | Добавить фазу в конец roadmap              |
| `/gsd-phase --insert 3 "…"`        | Вставить фазу (например 3.1)               |
| `/gsd-phase --remove 7`            | Удалить фазу и перенумеровать              |
| `/gsd-phase --edit 5`              | Изменить поля фазы                         |
| `/gsd-audit-milestone`             | Аудит покрытия milestone                   |
| `/gsd-validate-phase <N>`          | Аудит тестового покрытия фазы              |

## Навигация и сессия

| Команда                         | Назначение                               |
| ------------------------------- | ---------------------------------------- |
| `/gsd-progress`                 | Где проект в цикле; что делать дальше    |
| `/gsd-progress --next`          | Перейти к следующему шагу                |
| `/gsd-progress --next --auto`   | Цепочка шагов до упора                   |
| `/gsd-next`                     | Маршрутизация к лучшей следующей команде |
| `/gsd-resume-work`              | После `/clear` или нового чата           |
| `/gsd-resume-work --role <имя>` | Возобновить роль в multi-session setup   |
| `/gsd-pause-work`               | Handoff в `.planning/`                   |
| `/gsd-pause-work --report`      | Handoff + отчёт в `.planning/reports/`   |
| `/gsd-manager`                  | «Центр управления» командами и статусом  |

## Быстрые задачи и отладка

| Команда                     | Назначение                                                   |
| --------------------------- | ------------------------------------------------------------ |
| `/gsd-quick "описание"`     | Задача без полной фазы; артефакты в `.planning/quick/`       |
| `/gsd-fast`                 | Ещё более лёгкий режим (см. upstream)                        |
| `/gsd-debug "описание"`     | Структурированная отладка                                    |
| `/gsd-debug "…" --diagnose` | Анализ без автоматических правок                             |
| `/gsd-forensics`            | Read-only расследование состояния рабочего потока (workflow) |
| `/gsd-forensics "описание"` | С контекстом проблемы                                        |
| `/gsd-undo --phase NN`      | Откат коммитов фазы                                          |
| `/gsd-undo --plan NN-XX`    | Откат одного плана                                           |
| `/gsd-spike`, `/gsd-sketch` | Исследовательские артефакты (spike/sketch)                   |

После неудачного execute **не** перезапускайте слепо `/gsd-execute-phase` для точечных правок — чаще `/gsd-quick` или повтор verify.

## Настройка и диагностика

| Команда                        | Назначение                                           |
| ------------------------------ | ---------------------------------------------------- |
| `/gsd-settings`                | Интерактивное редактирование `.planning/config.json` |
| `/gsd-config`                  | Конфигурация профилей и расширенные опции            |
| `/gsd-config --profile budget` | Профиль модели с упором на экономию                  |
| `/gsd-health`                  | Целостность `.planning/`                             |
| `/gsd-health --repair`         | Автоисправление части предупреждений                 |
| `/gsd-health --context`        | Загрузка контекстного окна                           |
| `/gsd-update`                  | Обновление установленных артефактов GSD              |
| `/gsd-update --reapply`        | Вернуть локальные патчи после обновления             |

Подробности полей config — [Конфигурация GSD Core](Конфигурация%20GSD%20Core.md). Таблица «симптом → команда» — [Восстановление и устранение неполадок](Восстановление%20и%20устранение%20неполадок.md).

## Дополнительные ресурсы

- [GSD Core](GSD%20Core.md)
- [Инициализация GSD Core](Инициализация%20GSD%20Core.md)
- [COMMANDS.md](https://github.com/open-gsd/gsd-core/blob/main/docs/COMMANDS.md)
- [CLI-TOOLS.md](https://github.com/open-gsd/gsd-core/blob/main/docs/CLI-TOOLS.md) — `gsd-tools` вне slash-команд
