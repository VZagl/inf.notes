# Команды GSD Pi

## Содержание

- [Содержание](#содержание)
- [Введение](#введение)
- [Как вызывать команды](#как-вызывать-команды)
- [Сессия и режимы](#сессия-и-режимы)
- [Milestones и планирование](#milestones-и-планирование)
- [Quick и свободный ввод](#quick-и-свободный-ввод)
- [Git и worktree](#git-и-worktree)
- [Конфигурация и диагностика](#конфигурация-и-диагностика)
- [Отчёты и визуализация](#отчёты-и-визуализация)
- [CLI вне TUI](#cli-вне-tui)
- [Дополнительные ресурсы](#дополнительные-ресурсы)

---

## Введение

Сжатый справочник по командам **`/gsd …`** внутри сессии GSD Pi. **Когда** применять workflow — [Процесс работы с GSD Pi](Процесс%20работы%20с%20GSD%20Pi.md) и [Режим Auto в GSD Pi](Режим%20Auto%20в%20GSD%20Pi.md). Полный перечень с edge cases — [commands.md](https://github.com/open-gsd/gsd-pi/blob/main/docs/user-docs/commands.md) upstream (англ., большой объём).

## Как вызывать команды

- Запустите `gsd` в корне проекта.
- Вводите команды с префиксом `/gsd` (и вложенные подкоманды через пробел).
- Справка по категориям: `/gsd help`.

Некоторые низкоуровневые команды worktree — `/worktree` или `/wt` (см. upstream). В TUI предпочтительны `/gsd worktree` (`/gsd wt`).

## Сессия и режимы

| Команда             | Назначение                                                  |
| ------------------- | ----------------------------------------------------------- |
| `/gsd`, `/gsd next` | Пошаговый режим — один unit, затем пауза                    |
| `/gsd auto`         | Автономный цикл до паузы или завершения                     |
| `/gsd pause`        | Пауза auto с сохранением состояния                          |
| `/gsd stop`         | Остановить auto                                             |
| `/gsd status`       | Панель статуса                                              |
| `/gsd dispatch`     | Запустить конкретную фазу (research, plan, execute, …)      |
| `/gsd discuss`      | Обсуждение архитектуры (сначала `/gsd stop` в auto)         |
| `/gsd steer`        | Жёсткая коррекция планов во время исполнения                |
| `/gsd attention`    | Блокеры и открытые вопросы (только просмотр)                |
| `/gsd capture`      | Быстрая запись мысли (в том числе во время auto)            |
| `/gsd history`      | История исполнения (фильтры `--cost`, `--phase`, `--model`) |
| `/gsd usage`        | Заполнение контекстного окна и токены сессии                |
| `/gsd cleanup`      | Очистка состояния и устаревших worktree                     |
| `/gsd closeout`     | Повтор неудавшихся git-closeout действий                    |

## Milestones и планирование

| Команда                       | Назначение                             |
| ----------------------------- | -------------------------------------- |
| `/gsd new-project [--deep]`   | Bootstrap нового проекта               |
| `/gsd new-milestone [--deep]` | Новая milestone                        |
| `/gsd queue`                  | Очередь и порядок будущих milestones   |
| `/gsd skip`                   | Отменить slice/task с waiver           |
| `/gsd undo`                   | Показать эффект отката последнего unit |
| `/gsd undo --force`           | Выполнить откат                        |
| `/gsd validate-milestone`     | Проверка завершения milestone          |
| `/gsd verdict …`              | Явный вердикт для legacy milestone     |
| `/gsd extract-learnings`      | Извлечь уроки из завершённой milestone |
| `/gsd knowledge`              | Правила, паттерны, уроки проекта       |
| `/gsd memory`                 | Просмотр и удаление memories           |

## Quick и свободный ввод

| Команда                 | Назначение                                           |
| ----------------------- | ---------------------------------------------------- |
| `/gsd quick "…"`        | Короткая задача                                      |
| `/gsd quick --full "…"` | Quick + discuss + research + validate                |
| `/gsd do …`             | Маршрутизация свободного текста в подходящую команду |

Слияние прерванного quick — `/gsd cleanup quick` или пункт **Merge quick task** в TUI; headless — `gsd headless cleanup quick` ([Автоматизация вне сессии GSD Pi](Автоматизация%20вне%20сессии%20GSD%20Pi.md)).

## Git и worktree

| Команда                          | Назначение                      |
| -------------------------------- | ------------------------------- |
| `/gsd worktree list`             | Список worktree GSD             |
| `/gsd worktree merge [name]`     | Слить worktree в основную ветку |
| `/gsd worktree clean`            | Удалить пустые/слитые worktree  |
| `/gsd worktree remove [--force]` | Удалить worktree                |

Смысл изоляции — [Git и изоляция в GSD Pi](Git%20и%20изоляция%20в%20GSD%20Pi.md).

## Конфигурация и диагностика

| Команда                       | Назначение                                  |
| ----------------------------- | ------------------------------------------- |
| `/gsd prefs`                  | Мастер предпочтений (global/project)        |
| `/gsd mode`                   | Режим solo/team и согласованные git-дефолты |
| `/gsd model`                  | Смена модели в сессии                       |
| `/gsd keys`                   | Ключи вспомогательных инструментов          |
| `/gsd setup`                  | Глобальный статус и мастер настройки        |
| `/gsd show-config`            | Эффективная конфигурация                    |
| `/gsd doctor`                 | Здоровье проекта и `.gsd/`                  |
| `/gsd inspect`                | Схема БД, счётчики строк                    |
| `/gsd init`                   | Мастер инициализации `.gsd/`                |
| `/gsd migrate`                | Миграция legacy `.planning/` → `.gsd/`      |
| `/gsd recover`                | Импорт legacy markdown / recovery task      |
| `/gsd rebuild markdown`       | Пересборка проекций из БД                   |
| `/gsd update`, `/gsd upgrade` | Обновление GSD в сессии                     |

## Отчёты и визуализация

| Команда          | Назначение                                            |
| ---------------- | ----------------------------------------------------- |
| `/gsd visualize` | Визуализатор workflow                                 |
| `/gsd brief …`   | HTML-бриф (diagram, plan, diff, recap, table, slides) |
| `/gsd report`    | HTML-отчёты по milestones                             |
| `/gsd forensics` | Разбор сбоев auto mode                                |
| `/gsd logs`      | Логи активности и отладки                             |

## CLI вне TUI

В shell (не внутри TUI):

```bash
gsd quick --output-format json "…"
gsd headless status
gsd upgrade
```

Подробно — [Автоматизация вне сессии GSD Pi](Автоматизация%20вне%20сессии%20GSD%20Pi.md).

## Дополнительные ресурсы

- [Конфигурация GSD Pi](Конфигурация%20GSD%20Pi.md)
- [Расширения GSD Pi](Расширения%20GSD%20Pi.md) — `/gsd mcp`, skills
- [Commands Reference](https://github.com/open-gsd/gsd-pi/blob/main/docs/user-docs/commands.md) upstream
