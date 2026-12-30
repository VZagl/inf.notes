# Конфигурация GSD Core

## Содержание

- [Содержание](#содержание)
- [Введение](#введение)
- [Где лежит конфиг](#где-лежит-конфиг)
- [Как менять настройки](#как-менять-настройки)
- [Ключевые группы полей](#ключевые-группы-полей)
- [Профили моделей](#профили-моделей)
- [Git и ветки](#git-и-ветки)
- [Параллелизация и worktree](#параллелизация-и-worktree)
- [Workflow-переключатели](#workflow-переключатели)
- [Hooks в config](#hooks-в-config)
- [Дополнительные ресурсы](#дополнительные-ресурсы)

---

## Введение

Проектные настройки GSD Core хранятся в **`.planning/config.json`**. Файл появляется при `/gsd-new-project` или `/gsd-onboard`. Этот документ — обзор **смысла** групп настроек, без полной копии JSON-схемы.

Полная reference: [CONFIGURATION.md](https://github.com/open-gsd/gsd-core/blob/main/docs/CONFIGURATION.md). Установка runtime не дублируется здесь — [Установка GSD Core](Установка%20GSD%20Core.md).

## Где лежит конфиг

```text
.planning/config.json    # настройки workflow, моделей, git
```

Читается при старте workflows и subagents (`gsd-tools query config-get …`). В Claude Code при правке config во время сессии может сработать hot-reload через hook `FileChanged` (см. upstream install guide).

**Не путать** с конфигом Cursor (`settings.json`) или глобальным `~/.cursor/` — там лежат skills GSD, а не параметры milestone конкретного проекта.

## Как менять настройки

| Способ          | Когда                            |
| --------------- | -------------------------------- |
| `/gsd-settings` | Интерактивно, без ручного JSON   |
| `/gsd-config`   | Профили, advanced tuning         |
| Редактор        | Точечные правки при знании схемы |

После ручного редактирования при странном поведении — `/gsd-health`. Отсутствующие ключи частично восстанавливает `/gsd-health --repair`.

## Ключевые группы полей

Упрощённая карта верхнего уровня (имена как в upstream):

| Поле / блок       | Назначение                                                         |
| ----------------- | ------------------------------------------------------------------ |
| `mode`            | `interactive` vs более автоматические режимы                       |
| `granularity`     | Детализация планирования (`standard` и др.)                        |
| `model_profile`   | Имя профиля моделей (`balanced`, `budget`, …)                      |
| `model_overrides` | Переопределение модели per-agent                                   |
| `workflow`        | Включение research, plan_check, verifier, UI-шагов, TDD, worktrees |
| `parallelization` | Параллельные executors, лимиты                                     |
| `git`             | Стратегия веток, шаблоны имён, теги                                |
| `gates`           | Подтверждения перед переходами                                     |
| `hooks`           | Предупреждения о контексте, workflow guard                         |
| `planning`        | Коммитить ли docs планирования, sub_repos                          |
| `planner`         | Stall detection планировщика (порог минут)                         |
| `ship`            | Секции тела PR                                                     |
| `review`          | Внешние ревьюеры планов (plan bounce / convergence)                |

Пример минимального фрагмента (иллюстрация, не копируйте как единственный источник истины):

```json
{
	"model_profile": "balanced",
	"workflow": {
		"research": true,
		"plan_check": true,
		"verifier": true,
		"use_worktrees": true
	},
	"parallelization": {
		"enabled": true,
		"max_concurrent_agents": 3
	}
}
```

Актуальные defaults при создании проекта задаёт установщик / `/gsd-new-project`.

## Профили моделей

```text
/gsd-config --profile budget
```

Профиль меняет tier моделей для subagents (planner, executor, researcher). При высоких расходах upstream также советует отключить лишние **MCP (Model Context Protocol)** серверы в настройках IDE — их схемы инструментов съедают токены каждый ход.

Настройка профилей и Codex/Cursor особенности: [configure model profiles](https://github.com/open-gsd/gsd-core/blob/main/docs/how-to/configure-model-profiles.md).

## Git и ветки

Блок `git`:

- `branching_strategy` — `none` или стратегии с ветками на фазу/milestone;
- `phase_branch_template`, `milestone_branch_template` — шаблоны имён;
- `create_tag`, `repo_tagging` — теги при ship.

Связь с шагом Ship — [Процесс работы с GSD Core](Процесс%20работы%20с%20GSD%20Core.md).

## Параллелизация и worktree

`workflow.use_worktrees` и `parallelization.*` управляют изоляцией параллельных executors. При lock-ошибках сборки или pre-commit hooks:

```text
/gsd-settings   → parallelization.enabled: false
```

Worktree base mismatch (exit 42) — [Восстановление и устранение неполадок](Восстановление%20и%20устранение%20неполадок.md).

## Workflow-переключатели

Часто трогаемые флаги в `workflow` (смысл):

| Флаг                    | Эффект                             |
| ----------------------- | ---------------------------------- |
| `research`              | Researcher перед планом            |
| `plan_check`            | Отдельный plan-checker             |
| `verifier`              | Верификация после execute          |
| `skip_discuss`          | Пропуск Discuss (осторожно)        |
| `ui_phase`, `ui_review` | UI-контракт и ревью                |
| `tdd_mode`              | TDD-ориентация планов              |
| `nyquist_validation`    | Стратегия покрытия тестами в плане |
| `cross_ai_execution`    | Делегирование фазы внешнему CLI    |

Отключение research/plan_check ускоряет и удешевляет цикл на знакомом домене, но повышает риск промаха по требованиям.

## Hooks в config

`hooks.context_warnings` — предупреждения о заполнении окна (зависит от runtime statusline, на части сред ограничено).

`hooks.workflow_guard` — опциональные guard-хуки (часто выключены по умолчанию).

Регистрация событий в IDE — при **установке** GSD, не в `config.json` проекта.

## Дополнительные ресурсы

- [Команды GSD Core](Команды%20GSD%20Core.md) — `/gsd-settings`, `/gsd-config`, `/gsd-health`
- [Артефакты планирования](Артефакты%20планирования.md)
- [CONFIGURATION.md](https://github.com/open-gsd/gsd-core/blob/main/docs/CONFIGURATION.md)
- [FEATURES.md](https://github.com/open-gsd/gsd-core/blob/main/docs/FEATURES.md)
