# Система skills

## Содержание

- [Содержание](#содержание)
- [Понятия](#понятия)
- [using-superpowers](#using-superpowers)
- [Механика триггеров](#механика-триггеров)
- [Структура upstream](#структура-upstream)
- [writing-skills](#writing-skills)
- [Ручной вызов и явные фразы](#ручной-вызов-и-явные-фразы)
- [Диаграмма проверки skills](#диаграмма-проверки-skills)
- [См. также](#см-также)

---

## Понятия

**Skill** — пакет инструкций для агента: файл `SKILL.md` (frontmatter с `name` и `description`) плюс reference-файлы (техники, промпты, harness-специфика).

**Mandatory workflow** — если skill релевантен (часто по `description` в frontmatter), агент **обязан** его вызвать до ответа и действий, а не трактовать как совет.

**Composable** — skills комбинируются: сначала process-skills (brainstorming, systematic-debugging), затем implementation.

Полный перечень — [Справочник skills](Справочник%20skills.md).

## using-superpowers

Вход в систему. Ключевые правила (смысл upstream):

- Проверять skills **до любого** ответа, уточнений и чтения репозитория (кроме subagent, отправленного на конкретную задачу). Сначала вызывается релевантный skill (например **brainstorming**), а он уже задаёт, когда читать код («Look Before You Ask»).
- Если вероятность применимости skill ≥ 1% — **вызвать** и прочитать актуальный `SKILL.md`.
- Перед plan mode без brainstorming — сначала **brainstorming**.
- Пользовательские инструкции (`AGENTS.md`, явные указания человека) **выше** skills; skills **выше** дефолтного поведения модели.

Объявление в диалоге в духе «Using brainstorming to …» — норма upstream.

## Механика триггеров

1. **Описание в frontmatter** — harness и модель сопоставляют задачу пользователя с `description` skills (marketplace / plugin registry).
2. **Bootstrap** — `using-superpowers` в начале сессии (Pi: на каждый запрос провайдера; Muse/Cursor/Claude: hooks вроде `SessionStart` где настроено).
3. **Явные имена** — «use brainstorming», «invoke writing-plans».
4. **Цепочки** — после approval дизайна brainstorming требует только **writing-plans** следующим skill.

При «молчании» skill см. [Восстановление и диагностика](Восстановление%20и%20диагностика.md).

## Структура upstream

Типичные каталоги репозитория [obra/superpowers](https://github.com/obra/superpowers):

```text
skills/<skill-name>/SKILL.md   # библиотека
skills/<skill-name>/...        # reference, prompts
hooks/                         # session hooks (где применимо)
.agents/                       # общие материалы для agents
.cursor-plugin/                # интеграция Cursor
docs/README.*.md               # harness-специфика (Kimi, OpenCode, …)
tests/, evals/                 # тесты плагина и поведения skills
```

Пользователю обычно достаточно знать, что skills **поставляются плагином**, а не копируются вручную в каждый проект (кроме форков).

## writing-skills

Meta-skill для **авторов** и мейнтейнеров: как писать skills, тестировать поведение (Quorum evals, `superpowers-evals`), соблюдать кросс-harness совместимость. Upstream принимает немногие сторонние skills; см. Contributing в README.

В обычном продуктовом репозитории вызывать не нужно, если вы не разрабатываете свой skill.

## Ручной вызов и явные фразы

| Обычно **не** нужно                    | Когда явная фраза уместна                                           |
| -------------------------------------- | ------------------------------------------------------------------- |
| «запусти brainstorming» на каждой фиче | Диагностика: «diagnosing-superpowers»                               |
| Ручной перечень skills                 | «выполни план в режиме executing-plans» (экономия токенов)          |
|                                        | «parallel agents для задач 3 и 4»                                   |
|                                        | «skip brainstorming» / «just build it» — снимает ворота (осознанно) |

User instructions в `AGENTS.md` **coding-проекта** могут требовать подтверждения коммитов, язык и т.д. — они не отменяют Superpowers, пока человек явно не сказал иное.

## Диаграмма проверки skills

```mermaid
flowchart TD
  start["Новое сообщение пользователя"]
  bootstrap["using-superpowers:<br/>есть ли релевантный skill?"]
  invoke["Прочитать SKILL.md,<br/>следовать чеклисту"]
  act["Действие / ответ"]
  start --> bootstrap
  bootstrap -->|да| invoke --> act
  bootstrap -->|нет| act
```

## См. также

- [Глоссарий](Superpowers.md#glossary)
- [Справочник skills](Справочник%20skills.md)
- [Процесс работы с Superpowers](Процесс%20работы%20с%20Superpowers.md)
- [Установка Superpowers](Установка%20Superpowers.md)
- Upstream: [skills/using-superpowers/SKILL.md](https://github.com/obra/superpowers/blob/main/skills/using-superpowers/SKILL.md)
