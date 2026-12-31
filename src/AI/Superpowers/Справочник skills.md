# Справочник skills

## Содержание

- [Содержание](#содержание)
- [Сводная таблица](#сводная-таблица)
- [Пояснения по skills](#пояснения-по-skills)
  - [brainstorming](#brainstorming)
  - [writing-plans](#writing-plans)
  - [using-git-worktrees](#using-git-worktrees)
  - [subagent-driven-development](#subagent-driven-development)
  - [executing-plans](#executing-plans)
  - [test-driven-development](#test-driven-development)
  - [requesting-code-review](#requesting-code-review)
  - [receiving-code-review](#receiving-code-review)
  - [dispatching-parallel-agents](#dispatching-parallel-agents)
  - [finishing-a-development-branch](#finishing-a-development-branch)
  - [systematic-debugging](#systematic-debugging)
  - [verification-before-completion](#verification-before-completion)
  - [diagnosing-superpowers](#diagnosing-superpowers)
  - [using-superpowers](#using-superpowers)
  - [writing-skills](#writing-skills)
- [См. также](#см-также)

---

## Сводная таблица

Группы по [upstream README](https://github.com/obra/superpowers/blob/main/README.md).

| Skill (id)                     | Группа        | Когда активируется            | Ключевой результат                | Upstream                                                                                                 |
| ------------------------------ | ------------- | ----------------------------- | --------------------------------- | -------------------------------------------------------------------------------------------------------- |
| test-driven-development        | Testing       | Реализация поведения          | Тесты + код по RED-GREEN-REFACTOR | [SKILL.md](https://github.com/obra/superpowers/blob/main/skills/test-driven-development/SKILL.md)        |
| systematic-debugging           | Debugging     | Баги, неожиданное поведение   | Root cause, обоснованный фикс     | [SKILL.md](https://github.com/obra/superpowers/blob/main/skills/systematic-debugging/SKILL.md)           |
| verification-before-completion | Debugging     | Перед заявлением «готово»     | Проверенное воспроизведение       | [SKILL.md](https://github.com/obra/superpowers/blob/main/skills/verification-before-completion/SKILL.md) |
| diagnosing-superpowers         | Debugging     | Сбой сессии / skills          | Отчёт, scrubbed bundle, issue     | [SKILL.md](https://github.com/obra/superpowers/blob/main/skills/diagnosing-superpowers/SKILL.md)         |
| brainstorming                  | Collaboration | Любая новая/творческая работа | Дизайн, approval                  | [SKILL.md](https://github.com/obra/superpowers/blob/main/skills/brainstorming/SKILL.md)                  |
| writing-plans                  | Collaboration | Дизайн утверждён              | Implementation plan               | [SKILL.md](https://github.com/obra/superpowers/blob/main/skills/writing-plans/SKILL.md)                  |
| executing-plans                | Collaboration | План готов, inline режим      | Код в одной сессии                | [SKILL.md](https://github.com/obra/superpowers/blob/main/skills/executing-plans/SKILL.md)                |
| subagent-driven-development    | Collaboration | План готов, subagent режим    | Задачи + review по каждой         | [SKILL.md](https://github.com/obra/superpowers/blob/main/skills/subagent-driven-development/SKILL.md)    |
| dispatching-parallel-agents    | Collaboration | Независимые задачи            | Параллельное исполнение           | [SKILL.md](https://github.com/obra/superpowers/blob/main/skills/dispatching-parallel-agents/SKILL.md)    |
| requesting-code-review         | Collaboration | Веха / ветка / pre-merge      | Findings по severity              | [SKILL.md](https://github.com/obra/superpowers/blob/main/skills/requesting-code-review/SKILL.md)         |
| receiving-code-review          | Collaboration | Есть feedback                 | Итерации исправлений              | [SKILL.md](https://github.com/obra/superpowers/blob/main/skills/receiving-code-review/SKILL.md)          |
| using-git-worktrees            | Collaboration | Старт исполнения плана        | Ветка, worktree, baseline         | [SKILL.md](https://github.com/obra/superpowers/blob/main/skills/using-git-worktrees/SKILL.md)            |
| finishing-a-development-branch | Collaboration | План выполнен                 | Merge/PR/cleanup                  | [SKILL.md](https://github.com/obra/superpowers/blob/main/skills/finishing-a-development-branch/SKILL.md) |
| using-superpowers              | Meta          | Начало сессии / любая задача  | Выбор skills                      | [SKILL.md](https://github.com/obra/superpowers/blob/main/skills/using-superpowers/SKILL.md)              |
| writing-skills                 | Meta          | Авторство skills              | Новый/изменённый skill            | [SKILL.md](https://github.com/obra/superpowers/blob/main/skills/writing-skills/SKILL.md)                 |

## Пояснения по skills

### brainstorming

До кода вытягивает намерение вопросами, воспроизводит понимание, требует выбор подхода и утверждение дизайна. Мелкое изменение может быть показано целиком в чате; проект — design doc в `docs/superpowers/specs/`. После approval только **writing-plans**.

### writing-plans

Дробит работу на задачи с путями файлов и verification steps. План — основа для subagent или inline исполнения и для code review.

### using-git-worktrees

Создаёт изолированное рабочее место и зелёный тестовый baseline, чтобы отделить новую работу от `main`.

### subagent-driven-development

Отправляет subagent на одну задачу плана, затем review; цикл повторяется. Максимальная дисциплина плана при высокой стоимости.

### executing-plans

Реализует все задачи в текущем контексте; один итоговый review. Экономия токенов при большом контекстном окне.

### test-driven-development

Тест первым, наблюдаемое падение, минимальный код, рефакторинг. Код без тестов отбрасывается.

### requesting-code-review

Структурированное ревью относительно плана; critical findings останавливают работу.

### receiving-code-review

Обработка человеческого ревью: правки, уточнения, повторная верификация.

### dispatching-parallel-agents

Параллельные subagents на непересекающиеся задачи; требует аккуратного плана зависимостей.

### finishing-a-development-branch

Финальные тесты и выбор судьбы ветки с очисткой worktree.

### systematic-debugging

Фазы от симптома к root cause; техники для гонок и слоистых систем.

### verification-before-completion

Запрет на «починил» без повторного прогона проверок.

### diagnosing-superpowers

Разбор транскрипта сессии, поиск нарушений workflow skills; экспорт для issue.

### using-superpowers

Обязательная проверка skills до действий; приоритет process-skills; red flags против рационализаций.

### writing-skills

Методология для разработчиков плагина: структура skill, evals, кросс-harness тесты.

## См. также

- [Глоссарий](Superpowers.md#glossary)
- [Система skills](Система%20skills.md)
- [Процесс работы с Superpowers](Процесс%20работы%20с%20Superpowers.md)
- [Superpowers.md](Superpowers.md)
