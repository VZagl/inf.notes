# Git и изоляция в GSD Pi

## Содержание

- [Содержание](#содержание)
- [Введение](#введение)
- [Роль Git в workflow](#роль-git-в-workflow)
- [Режимы изоляции](#режимы-изоляции)
- [Сравнение режимов](#сравнение-режимов)
- [Ветки milestone и коммиты](#ветки-milestone-и-коммиты)
- [Worktree вручную](#worktree-вручную)
- [Режимы solo и team](#режимы-solo-и-team)
- [Автоматические pull request](#автоматические-pull-request)
- [Самовосстановление](#самовосстановление)
- [Дополнительные ресурсы](#дополнительные-ресурсы)

---

## Введение

Документ про **стратегию Git** в GSD Pi: где выполняется код, как изолируются milestones и как сливается результат. Состояние планов в `.gsd/` — [Состояние проекта и каталог .gsd](Состояние%20проекта%20и%20каталог%20.gsd.md). Команды worktree — [Команды GSD Pi](Команды%20GSD%20Pi.md). Auto mode создаёт worktree автоматически — [Режим Auto в GSD Pi](Режим%20Auto%20в%20GSD%20Pi.md).

Upstream: [git-strategy.md](https://github.com/open-gsd/gsd-pi/blob/main/docs/user-docs/git-strategy.md).

## Роль Git в workflow

GSD считает git **источником истины для кода**. Перед крупной работой:

```bash
git status
```

Базовый checkout должен быть понятен вам; изоляция milestone не отменяет необходимости осознанного старта на основной ветке.

## Режимы изоляции

Настройка в `.gsd/PREFERENCES.md` (или через `/gsd prefs`):

```yaml
git:
  isolation: none
```

Допустимые значения: `none` (по умолчанию), `worktree`, `branch`.

## Сравнение режимов

| Режим      | Где правится код         | Ветка                                        | Когда уместно                                           |
| ---------- | ------------------------ | -------------------------------------------- | ------------------------------------------------------- |
| `none`     | Корень проекта           | Текущая ветка, без отдельной milestone-ветки | Малые проекты, hot-reload, минимум накладных расходов   |
| `worktree` | `.gsd-worktrees/<name>/` | `milestone/<id>`                             | Полная файловая изоляция между milestones               |
| `branch`   | Корень проекта           | `milestone/<id>`                             | Репозитории с submodules, где worktree ведут себя плохо |

**worktree:** при завершении milestone изменения часто **squash-merge** (одним коммитом) в основную ветку; каталог worktree и служебная ветка удаляются.

**none:** коммиты идут последовательно на текущей ветке с conventional messages; отдельного merge-step нет.

Worktree требует хотя бы одного коммита в репозитории; в пустом репозитории GSD может временно вести себя как `none`, пока не появится первый коммит.

## Ветки milestone и коммиты

В worktree/branch режиме на ветке milestone — **последовательные коммиты** (не отдельная ветка на каждый slice). Пример сообщения:

```text
feat: core type definitions

GSD-Task: M001/S01/T01
```

`merge_strategy` (часто `squash`) задаёт, как milestone попадает в `main` или другую integration-ветку. Имя основной ветки — `git.main_branch` (по умолчанию `main`).

## Worktree вручную

В сессии:

```text
/gsd worktree list
/gsd worktree merge [name]
/gsd worktree clean
/gsd worktree remove [--force]
```

Низкоуровневые команды: `/worktree create`, `/worktree switch`, `/worktree merge`, `/worktree import-db` (когда БД worktree расходится с корнем проекта).

Ограничения: каталог worktree не должен быть symlink/junction; имена — буквы, цифры, `-`, `_`. При конфликте merge GSD сохраняет worktree до ручного разрешения.

## Режимы solo и team

Пресет `mode: solo` / `mode: team` задаёт дефолты для `git.auto_push`, `git.push_branches`, `git.pre_merge_check`, `unique_milestone_ids` ([Конфигурация GSD Pi](Конфигурация%20GSD%20Pi.md)). Любое явное поле в `git:` перекрывает пресет.

## Автоматические pull request

Для Gitflow-подобных процессов:

```yaml
git:
  auto_push: true
  auto_pr: true
  pr_target_branch: develop
```

Требуется установленный и авторизованный `gh` CLI (GitHub CLI). PR (pull request — запрос на включение изменений) создаётся при завершении milestone.

## Самовосстановление

GSD пытается обработать типичные проблемы: устаревшие lock-файлы, прерванные rebase, «осиротевшие» worktree. Ручная проверка:

```text
/gsd doctor
```

Detached HEAD на корне проекта: merge и worktree-потоки **останавливаются**, пока вы не переключитесь на нужную integration-ветку.

## Дополнительные ресурсы

- [Git Strategy](https://github.com/open-gsd/gsd-pi/blob/main/docs/user-docs/git-strategy.md) upstream
- [Режим Auto в GSD Pi](Режим%20Auto%20в%20GSD%20Pi.md)
- [Working in Teams](https://github.com/open-gsd/gsd-pi/blob/main/docs/user-docs/working-in-teams.md) upstream
