# Конфигурация GSD Pi

## Содержание

- [Содержание](#содержание)
- [Введение](#введение)
- [Где лежат настройки](#где-лежат-настройки)
- [Формат PREFERENCES.md](#формат-preferencesmd)
- [Global и project](#global-и-project)
- [Мастер /gsd prefs](#мастер-gsd-prefs)
- [Режимы solo и team](#режимы-solo-и-team)
- [Модели по фазам](#модели-по-фазам)
- [Ключи инструментов](#ключи-инструментов)
- [Переменные окружения](#переменные-окружения)
- [Веб-конфигуратор](#веб-конфигуратор)
- [Ошибки в файле предпочтений](#ошибки-в-файле-предпочтений)
- [Дополнительные ресурсы](#дополнительные-ресурсы)

---

## Введение

Документ про **настройки** GSD Pi: файлы предпочтений, модели, режимы workflow и ключи вспомогательных **API (application programming interface)**. Установка CLI — [Установка GSD Pi](Установка%20GSD%20Pi.md). Провайдеры LLM — [Провайдеры моделей GSD Pi](Провайдеры%20моделей%20GSD%20Pi.md). Git-поведение в предпочтениях — [Git и изоляция в GSD Pi](Git%20и%20изоляция%20в%20GSD%20Pi.md).

## Где лежат настройки

| Область            | Путь                                       | Назначение                       |
| ------------------ | ------------------------------------------ | -------------------------------- |
| Global             | `~/.gsd/PREFERENCES.md`                    | Все проекты на машине            |
| Project            | `.gsd/PREFERENCES.md`                      | Только текущий репозиторий       |
| Ключи инструментов | `~/.gsd/agent/auth.json`                   | Поиск, Context7 и др.            |
| Модели (кастом)    | `~/.gsd/models.json` и проектные overrides | Локальные и совместимые endpoint |

Каталог `~/.gsd/` можно перенести через переменную `GSD_HOME`.

## Формат PREFERENCES.md

YAML frontmatter внутри markdown-файла:

```yaml
---
version: 1
models:
  research: claude-sonnet-4-6
  planning: claude-opus-4-6
  execution: claude-sonnet-4-6
  completion: claude-sonnet-4-6
skill_discovery: suggest
auto_supervisor:
  soft_timeout_minutes: 20
  idle_timeout_minutes: 10
  hard_timeout_minutes: 30
budget_ceiling: 50.00
token_profile: balanced
planning_depth: standard
git:
  isolation: none
  auto_push: false
---
```

Управление интерактивно: `/gsd prefs`, `/gsd prefs status`, `/gsd show-config`.

## Global и project

**Слияние при загрузке:**

- Скаляры (`budget_ceiling`, `planning_depth`): значение проекта перекрывает global, если задано.
- Массивы (`always_use_skills` и подобные): конкатенация (сначала global, затем project).
- Объекты (`models`, `git`, `auto_supervisor`): поверхностное слияние, ключи project перекрывают global.

## Мастер /gsd prefs

| Команда              | Действие                             |
| -------------------- | ------------------------------------ |
| `/gsd prefs`         | Мастер global (по умолчанию)         |
| `/gsd prefs global`  | Явно global                          |
| `/gsd prefs project` | Настройки проекта                    |
| `/gsd prefs status`  | Какие файлы есть и итоговые значения |

Устаревшая команда `/gsd config` для ключей инструментов заменена на `/gsd keys` и `/gsd setup` ([Команды GSD Pi](Команды%20GSD%20Pi.md)).

## Режимы solo и team

```text
/gsd mode
```

или в YAML:

```yaml
mode: solo
```

| Параметр (типовые дефолты) | `solo`  | `team`  |
| -------------------------- | ------- | ------- |
| `git.auto_push`            | `true`  | `false` |
| `git.push_branches`        | `false` | `true`  |
| `git.pre_merge_check`      | `false` | `true`  |
| `unique_milestone_ids`     | `false` | `true`  |

Явные поля в `git:` и других секциях **перекрывают** дефолты режима. Без поля `mode` в старых конфигах поведение не меняется автоматически.

## Модели по фазам

Ключи в `models:` задают, какая модель используется на research, planning, execution и completion. Смена в сессии: `/gsd model`. Список доступных моделей зависит от [провайдера](Провайдеры%20моделей%20GSD%20Pi.md).

`budget_ceiling` и `token_profile` ограничивают расход; отчёты — `/gsd session-report`, `/gsd usage`.

## Ключи инструментов

`/gsd keys` сохраняет ключи в `~/.gsd/agent/auth.json`; при старте сессии они подставляются в окружение.

| Инструмент    | Переменная          | Зачем                              |
| ------------- | ------------------- | ---------------------------------- |
| Tavily Search | `TAVILY_API_KEY`    | Веб-поиск для не-Anthropic моделей |
| Brave Search  | `BRAVE_API_KEY`     | Веб-поиск                          |
| Firecrawl     | `FIRECRAWL_API_KEY` | Поиск и извлечение страниц         |
| Context7      | `CONTEXT7_API_KEY`  | Документация библиотек             |

Переменные окружения в shell **имеют приоритет** над сохранёнными ключами. У моделей Anthropic часто есть встроенный поиск — отдельный Brave/Tavily не обязателен.

## Переменные окружения

Полный список — [configuration.md — Environment variables](https://github.com/open-gsd/gsd-pi/blob/main/docs/user-docs/configuration.md) upstream. Частые:

- `GSD_HOME` — корень глобального состояния вместо `~/.gsd/`.
- `CURSOR_API_KEY` — для провайдера cursor-agent.
- `GSD_BROWSER_ENGINE` — выбор движка браузерной автоматизации (`gsd-browser` / `playwright` / `off`).

Веб-сервер: `GSD_WEB_NO_AUTH`, `GSD_WEB_ALLOW_UNAUTHENTICATED_LAN` — [Веб-интерфейс GSD Pi](Веб-интерфейс%20GSD%20Pi.md).

## Веб-конфигуратор

[pi.opengsd.net](https://pi.opengsd.net/) позволяет собрать `PREFERENCES.md`, `models.json` и `settings.json` в браузере и скачать архив для `~/.gsd/`. Удобно, если нет доступа к редактору на машине или нужно быстро переключить профили моделей.

## Ошибки в файле предпочтений

GSD **не падает** из-за битого YAML: применяются безопасные дефолты, а ошибка видна в `/gsd doctor` и уведомлениях при старте. Исправьте frontmatter (закрывающий `---`, отступы, типы полей).

## Дополнительные ресурсы

- [Configuration](https://github.com/open-gsd/gsd-pi/blob/main/docs/user-docs/configuration.md) upstream
- [Восстановление и устранение неполадок GSD Pi](Восстановление%20и%20устранение%20неполадок%20GSD%20Pi.md)
- [Индекс GSD Pi](GSD%20Pi.md)
