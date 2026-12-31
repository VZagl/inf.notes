# Superpowers

## Содержание

- [Содержание](#содержание)
- [Общая информация](#общая-информация)
- [Определение](#определение)
- [Философия](#философия)
  - [Принципы implementation plan](#принципы-implementation-plan)
- [Как это работает](#как-это-работает)
- [Карта мануала](#карта-мануала)
- [Когда уместен Superpowers](#когда-уместен-superpowers)
- [Глоссарий](#глоссарий)
- [См. также](#см-также)
- [Применение](#применение)
- [Статус документации](#статус-документации)

---

## Общая информация

**Репозиторий upstream:** [github.com/obra/superpowers](https://github.com/obra/superpowers)  
**Лицензия:** MIT  
**Автор и команда:** [Jesse Vincent](https://blog.fsck.com) и [Prime Radiant](https://primeradiant.com)  
**Discord:** [сообщество](https://discord.gg/35wsABTejz) — вопросы, обмен опытом  
**Issues:** [github.com/obra/superpowers/issues](https://github.com/obra/superpowers/issues)  
**Анонсы релизов:** [primeradiant.com/superpowers](https://primeradiant.com/superpowers/)

Superpowers — методология разработки с coding-агентами и **библиотека composable skills**, которые подключаются к harness (Cursor, Claude Code, Codex и др.). Этот каталог — **локальный мануал на русском** в репозитории заметок `inf.notes.!`; он не заменяет upstream README и не является дословным переводом `SKILL.md`.

**Важно:** этот файл — документация о Superpowers; в **coding-проекте** с плагином действуют skills и `AGENTS.md` того проекта. Сочетание с Memory Bank, GSD, OpenSpec — [Сравнение с другими подходами](Сравнение%20с%20другими%20подходами.md).

## Определение

Superpowers задаёт **обязательный workflow** для агента: перед кодом — намерение и дизайн, затем план с путями и проверками, изоляция ветки/worktree, исполнение с TDD, код-ревью, завершение ветки. Skills **срабатывают автоматически** по описаниям и bootstrap (`using-superpowers`); пользователю не нужно запоминать порядок вызовов — агент обязан проверять релевантные skills до действий.

Библиотека включает 15 skills (тестирование, отладка, совместная работа, meta); полный список — в [Справочник skills](Справочник%20skills.md). Термины мануала — в [Глоссарии](#glossary).

## Философия

По разделу **Philosophy** upstream [README](https://github.com/obra/superpowers/blob/main/README.md):

- **Test-Driven Development (TDD)** — тесты до продуктового кода; цикл RED → GREEN → REFACTOR (см. [Глоссарий](#glossary)).
- **Systematic over ad-hoc** — системный процесс вместо угадывания (особенно при отладке).
- **Complexity reduction** — снижение сложности как цель.
- **Evidence over claims** — успех только после проверки; skill **verification-before-completion**.

### Принципы implementation plan

По разделу **How it works** того же README (относится к **writing-plans**, не к заголовку Philosophy):

- **YAGNI** — не добавлять функциональность «на будущее».
- **DRY** — не дублировать логику без нужды.
- План достаточно детален для исполнителя с **минимальным контекстом**: точные пути файлов, шаги верификации, red/green TDD в задачах.

## Как это работает

Краткая цепочка (детали — [Процесс работы с Superpowers](Процесс%20работы%20с%20Superpowers.md)):

1. **brainstorming** — уточнение намерения, дизайн, согласование с человеком.
2. **writing-plans** — implementation plan: задачи, точные пути файлов, шаги верификации.
3. **using-git-worktrees** — ветка, setup, чистый baseline тестов.
4. **subagent-driven-development** или **executing-plans** — исполнение плана (с разной стоимостью токенов).
5. **test-driven-development** — во время реализации.
6. **requesting-code-review** / **receiving-code-review** — на вехах и перед merge.
7. **finishing-a-development-branch** — тесты, merge / PR / оставить ветку, cleanup.

Агент **не должен** сразу писать код на запрос вроде «сделай todo на React» — сначала включается brainstorming (это же служит проверкой установки).

## Карта мануала

| Файл                                                                    | О чём                                                |
| ----------------------------------------------------------------------- | ---------------------------------------------------- |
| [Установка Superpowers](Установка%20Superpowers.md)                     | Cursor (приоритет), обновление, телеметрия, проверка |
| [Установка на другие harness](Установка%20на%20другие%20harness.md)     | Таблица harness и команды                            |
| [Процесс работы с Superpowers](Процесс%20работы%20с%20Superpowers.md)   | Сквозной workflow, mermaid, сценарии                 |
| [Система skills](Система%20skills.md)                                   | Устройство skills, bootstrap, триггеры               |
| [Исполнение планов](Исполнение%20планов.md)                             | writing-plans, subagent vs inline, parallel          |
| [Git и worktrees](Git%20и%20worktrees.md)                               | using-git-worktrees, finishing-a-development-branch  |
| [Тестирование и отладка](Тестирование%20и%20отладка.md)                 | TDD, systematic-debugging, verification              |
| [Код-ревью](Код-ревью.md)                                               | requesting / receiving code review                   |
| [Справочник skills](Справочник%20skills.md)                             | 15 skills + ссылки на upstream                       |
| [Восстановление и диагностика](Восстановление%20и%20диагностика.md)     | diagnosing-superpowers                               |
| [Сравнение с другими подходами](Сравнение%20с%20другими%20подходами.md) | Memory Bank, GSD, OpenSpec                           |
| [План мануала Superpowers](План%20мануала%20Superpowers.md)             | Мета: структура и критерии готовности                |

## Когда уместен Superpowers

| Ситуация                                                   | Уместность                                                               |
| ---------------------------------------------------------- | ------------------------------------------------------------------------ |
| Новая фича или нетривиальное изменение в продуктовом коде  | Высокая — полный цикл дизайн → план → TDD → ревью                        |
| Brownfield в существующем репозитории                      | Высокая — brainstorming опирается на код; worktree изолирует работу      |
| Мелкий фикс в одном месте                                  | Частичная — brainstorming может свернуться в короткий дизайн в сообщении |
| Только документация / заметки без coding-агента с плагином | Низкая — методология для harness с установленным Superpowers             |
| Нужны формальные delta-спеки в `openspec/`                 | Сочетать осознанно — см. сравнение с OpenSpec                            |
| Команда уже на Memory Bank slash-командах                  | Возможен конфликт инструкций в одном repo — см. сравнение                |

## Глоссарий

<a id="glossary"></a>

Краткие определения терминов, встречающихся в мануале Superpowers.

| Термин                                          | Определение                                                                                                                                        |
| ----------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------- |
| **AGENTS.md**                                   | Файл правил для coding-агента в репозитории проекта; имеет приоритет над skills, если не сказано иное.                                             |
| **approval**                                    | Явное согласование человека (дизайн, план, подход); ворота перед кодом и **writing-plans**.                                                        |
| **baseline**                                    | Зафиксированное «здоровое» состояние до ваших изменений (часто — зелёные тесты в worktree).                                                        |
| **bootstrap**                                   | Автоматическая подстановка skill **using-superpowers** в начале сессии или запроса (зависит от harness).                                           |
| **brownfield**                                  | Доработка существующего кода и репозитория (противоположность greenfield).                                                                         |
| **CI (Continuous Integration)**                 | Автоматические проверки (тесты, линтеры) при push или PR на сервере Git.                                                                           |
| **cleanup**                                     | Удаление временных ресурсов (worktree, ветки) после merge/PR или по выбору пользователя.                                                           |
| **CLI (Command Line Interface)**                | Интерфейс программы через команды в терминале.                                                                                                     |
| **coding-агент**                                | ИИ-ассистент, который правит код и выполняет команды в проекте (режим Agent в Cursor и аналоги).                                                   |
| **compaction**                                  | Сжатие длинной истории чата в harness; может сбросить bootstrap (см. Hermes).                                                                      |
| **composable skills**                           | Skills комбинируются: сначала process-skills (brainstorming, systematic-debugging), затем реализация.                                              |
| **critical / major / minor**                    | Уровни **severity** замечаний код-ревью; **critical** обычно блокирует прогресс.                                                                   |
| **delta-specs**                                 | Изменения спецификации в методологиях вроде OpenSpec (`openspec/changes/`); не путать с implementation plan Superpowers.                           |
| **design doc**                                  | Документ дизайна до кода; в software-репо часто `docs/superpowers/specs/YYYY-MM-DD-<topic>-design.md`.                                             |
| **DRY (Don't Repeat Yourself)**                 | Не дублировать одну и ту же логику без необходимости (принцип плана, см. «Принципы implementation plan»).                                          |
| **enterprise**                                  | Корпоративное использование; коммерческая поддержка — sales@primeradiant.com.                                                                      |
| **evidence over claims**                        | Не заявлять «готово» без повторной проверки (тесты, воспроизведение).                                                                              |
| **executing-plans**                             | Режим исполнения плана **inline** — все задачи в одной сессии, одно финальное ревью.                                                               |
| **feedback**                                    | Замечания ревьюера (человек или skill **receiving-code-review**).                                                                                  |
| **findings**                                    | Список замечаний код-ревью с **severity**.                                                                                                         |
| **frontmatter**                                 | Метаданные в начале `SKILL.md` (`name`, `description`) для сопоставления задачи и skill.                                                           |
| **GSD (Get Shit Done)**                         | Отдельная методология (open-gsd): план, subagents, `.planning/` / `.gsd/`; сравнение — без привязки к мануалам других подходов в этом repo.        |
| **greenfield**                                  | Новый проект или репозиторий без наследуемого кода.                                                                                                |
| **GREEN**                                       | Фаза TDD: тест проходит после минимальной реализации.                                                                                              |
| **harness**                                     | «Оболочка» coding-агента: Cursor, Claude Code, Codex, Pi и др.; плагин Superpowers ставится **на каждый** harness отдельно.                        |
| **hook**                                        | Обработчик события сессии (например `SessionStart`) для bootstrap skills.                                                                          |
| **implementation plan**                         | План реализации после утверждённого дизайна: задачи, пути файлов, шаги верификации (skill **writing-plans**).                                      |
| **inline**                                      | Исполнение в текущем чате без отдельного subagent на каждую задачу (**executing-plans**).                                                          |
| **issue**                                       | Запись о баге на GitHub (например github.com/obra/superpowers/issues).                                                                             |
| **mandatory workflow**                          | Обязательный процесс: релевантный skill нужно вызвать, а не «по желанию».                                                                          |
| **marketplace**                                 | Каталог плагинов harness (Cursor, Claude Code и т.д.).                                                                                             |
| **Memory Bank System**                          | Методология с артефактами в `memory-bank/` и slash-командами; сравнение в [Сравнение с другими подходами](Сравнение%20с%20другими%20подходами.md). |
| **merge**                                       | Слияние ветки с основной линией разработки (локально или на remote).                                                                               |
| **meta (группа skills)**                        | Skills про саму систему: **using-superpowers**, **writing-skills**.                                                                                |
| **milestone (веха)**                            | Значимая точка плана, после которой уместно **requesting-code-review**.                                                                            |
| **MIT (MIT License)**                           | Разрешительная лицензия upstream Superpowers.                                                                                                      |
| **monorepo**                                    | Один Git-репозиторий с несколькими пакетами/приложениями; setup и тесты могут требовать корневых команд.                                           |
| **OpenSpec**                                    | Методология спецификаций и change proposals (`openspec/changes/`, CLI `@fission-ai/openspec`); сравнение — в файле сравнения.                      |
| **opt-out**                                     | Явный отказ пользователя от шага процесса (например «skip brainstorming», «просто сделай»).                                                        |
| **plugin**                                      | Пакет Superpowers для harness (skills, интеграция, hooks).                                                                                         |
| **post-compaction hook**                        | Обработчик после compaction; у Hermes отсутствует — bootstrap может пропасть.                                                                      |
| **PR (pull request)**                           | Запрос на проверку и включение ветки в общую линию на Git-forge.                                                                                   |
| **pre-merge**                                   | Перед слиянием ветки; типичная точка **requesting-code-review**.                                                                                   |
| **protected branches**                          | Ветки на remote с ограничениями (обязательный CI, запрет прямого push).                                                                            |
| **RED**                                         | Фаза TDD: написан падающий тест, падение ожидаемое.                                                                                                |
| **REFACTOR**                                    | Фаза TDD: улучшение кода при зелёных тестах.                                                                                                       |
| **reference (файл skill)**                      | Дополнительные материалы рядом с `SKILL.md` (техники, промпты).                                                                                    |
| **regression (регрессия)**                      | Поломка ранее работавшего поведения; baseline отделяет старые от ваших.                                                                            |
| **repo (репозиторий)**                          | Проект под Git; для Superpowers обычно **coding-репозиторий** с плагином в harness.                                                                |
| **root cause**                                  | Первопричина бага (skill **systematic-debugging**).                                                                                                |
| **scaffolding**                                 | Автоматическая заготовка проекта (файлы, `package.json`, шаблоны) до согласованного дизайна.                                                       |
| **scrubbed bundle**                             | Экспорт транскрипта сессии без секретов проекта (для issue, **diagnosing-superpowers**).                                                           |
| **severity**                                    | Критичность замечания ревью (critical / major / minor и т.п.).                                                                                     |
| **ship**                                        | Завершение итерации продукта в методологиях вроде GSD; в Superpowers близкий смысл — **finishing-a-development-branch**.                           |
| **skill**                                       | Именованный набор инструкций для агента: каталог с `SKILL.md` в плагине Superpowers.                                                               |
| **slash-команда**                               | Команда чата вида `/plan`, `/add-plugin` (синтаксис зависит от harness).                                                                           |
| **spec compliance**                             | Соответствие кода плану и дизайну (проверка при ревью subagent-режима).                                                                            |
| **spike**                                       | Быстрый черновой прототип «для ощущения»; по **brainstorming** не подменяет полный цикл без согласия.                                              |
| **subagent**                                    | Отдельный запуск агента на одну задачу с узким контекстом (**subagent-driven-development**).                                                       |
| **subagent-driven-development**                 | Режим: subagent на задачу плана + ревью после каждой задачи.                                                                                       |
| **systematic debugging**                        | Отладка по фазам (воспроизведение → гипотезы → root cause → фикс + verification).                                                                  |
| **TDD (Test-Driven Development)**               | Разработка через тесты: RED → GREEN → REFACTOR; skill **test-driven-development**.                                                                 |
| **telemetry (телеметрия)**                      | Опциональная передача версии Superpowers при загрузке visual companion; отключение — `SUPERPOWERS_DISABLE_TELEMETRY`.                              |
| **token (токен)**                               | Единица объёма контекста/ответа модели; subagent-режим обычно дороже **executing-plans**.                                                          |
| **upstream**                                    | Официальный репозиторий [obra/superpowers](https://github.com/obra/superpowers).                                                                   |
| **user rules**                                  | Глобальные или проектные правила пользователя в harness; могут конфликтовать с skills.                                                             |
| **verification**                                | Проверка результата (команды тестов, воспроизведение); skill **verification-before-completion**.                                                   |
| **visual companion**                            | Опциональная браузерная вкладка для mockup в **brainstorming** (см. телеметрию).                                                                   |
| **worktree (git worktree)**                     | Отдельная рабочая копия того же репозитория в другой папке, обычно на отдельной ветке.                                                             |
| **workflow**                                    | Упорядоченная цепочка skills от brainstorming до finishing branch.                                                                                 |
| **YAGNI (You Aren't Gonna Need It)**            | Не реализовывать то, что не нужно сейчас (принцип плана).                                                                                          |
| **condition-based-waiting**                     | Техника **systematic-debugging** для асинхронности и флейков.                                                                                      |
| **defense-in-depth**                            | Техника отладки/защиты на нескольких уровнях (reference systematic-debugging).                                                                     |
| **dispatching-parallel-agents**                 | Параллельные subagents на **независимые** задачи одного плана.                                                                                     |
| **environment variable (переменная окружения)** | Пара имя=значение в ОС или настройках среды (например `SUPERPOWERS_DISABLE_TELEMETRY=true`).                                                       |
| **flaky test (флейк)**                          | Нестабильный тест: то проходит, то падает без изменения кода.                                                                                      |
| **plugin registry**                             | Реестр skills/плагинов в harness для сопоставления по `description`.                                                                               |
| **process-skills**                              | Skills, задающие подход (brainstorming, systematic-debugging), до implementation-skills.                                                           |
| **Quorum evals**                                | Набор оценок поведения skills (upstream **writing-skills**, репозиторий superpowers-evals).                                                        |
| **spec-framework**                              | Методология, где главный артефакт — формальная спецификация (например OpenSpec), а не только plugin skills.                                        |
| **ad-hoc**                                      | Подход «как получится», без системы; противопоставляется systematic over ad-hoc.                                                                   |
| **Agent chat**                                  | Режим чата coding-агента в Cursor (отличается от обычного чата и от терминала).                                                                    |
| **coding-репозиторий**                          | Репозиторий с продуктовым кодом, где применяется workflow Superpowers (не каталог заметок о методологии).                                          |
| **exec**                                        | Фаза исполнения утверждённого плана (после **using-git-worktrees**).                                                                               |
| **Git-forge**                                   | Сервис хостинга Git (GitHub, Origin и т.д.) для PR и remote-веток.                                                                                 |
| **implementation-skills**                       | Skills реализации (TDD, доменные), после **process-skills**.                                                                                       |
| **main**                                        | Основная ветка репозитория (часто `main` или `master`).                                                                                            |
| **meta-skill**                                  | Skill про систему skills (**using-superpowers**, **writing-skills**).                                                                              |
| **plan mode**                                   | Режим планирования в harness; по **using-superpowers** перед ним нужен **brainstorming**.                                                          |
| **provider (запрос к провайдеру)**              | Вызов модели у backend harness; у Pi bootstrap на каждый такой запрос.                                                                             |
| **recon**                                       | Разведка по коду/артефактам до вопросов пользователю (**brainstorming**, brownfield).                                                              |
| **review**                                      | Код-ревью в смысле skills **requesting-code-review** / **receiving-code-review**.                                                                  |
| **root-cause-tracing**                          | Reference **systematic-debugging** для поиска первопричины.                                                                                        |
| **setup (проекта)**                             | Установка зависимостей и сборка в чистом worktree (install, build).                                                                                |
| **software-репо**                               | Репозиторий с исходным кодом приложения (в отличие от repo только с заметками).                                                                    |
| **superpowers-evals**                           | Upstream-репозиторий тестов поведения skills (Quorum evals).                                                                                       |
| **writing-good-tests.md**                       | Reference в **test-driven-development** про качество тестов.                                                                                       |
| **атрифактный слой**                            | Где живут правила процесса: только plugin, файлы в repo (Memory Bank), spec-framework.                                                             |
| **зелёные тесты**                               | Все релевантные тесты проходят (идиом «green» в TDD).                                                                                              |
| **локальная линия**                             | Основная ветка разработки при локальном merge (без обязательного push).                                                                            |
| **blocker**                                     | Замечание ревью, останавливающее прогресс (обычно **critical**).                                                                                   |
| **Hermes Agent**                                | Harness без **post-compaction hook**; после длинной сессии возможна потеря bootstrap.                                                              |
| **Pi**                                          | Harness с инъекцией **using-superpowers** на каждый запрос к **provider**.                                                                         |
| **proposal (OpenSpec)**                         | Предложение изменения в OpenSpec до реализации; не заменяет **implementation plan** Superpowers.                                                   |
| **release notes**                               | Заметки о версии плагина (upstream RELEASE-NOTES при сверке мануала).                                                                              |
| **scope**                                       | Границы задачи или плана (что входит и не входит).                                                                                                 |
| **SKILL.md**                                    | Главный файл инструкций одного skill в плагине Superpowers.                                                                                        |
| **tasks.md**                                    | Список задач в артефактах OpenSpec; при сочетании с Superpowers дополняется планом skill, не подменяет delta-specs.                                |
| **transcript (транскрипт)**                     | Лог сессии агента; разбирается **diagnosing-superpowers**.                                                                                         |

## См. также

- Upstream: [README.md](https://github.com/obra/superpowers/blob/main/README.md), [AGENTS.md](https://github.com/obra/superpowers/blob/main/AGENTS.md)
- Анонс: [Superpowers release (2025-10-09)](https://blog.fsck.com/2025/10/09/superpowers/)
- Авторам skills: upstream skill **writing-skills**

## Применение

1. Установите плагин в Cursor: [Установка Superpowers](Установка%20Superpowers.md).
2. Проверьте сессию тестовым промптом («сделай react todo list») в **любом** репозитории (в т.ч. пустом): важно поведение агента, а не сборка React — до кода должен включиться **brainstorming**.
3. Для ежедневной работы ориентируйтесь на [Процесс работы с Superpowers](Процесс%20работы%20с%20Superpowers.md); при сбоях — [Восстановление и диагностика](Восстановление%20и%20диагностика.md).
4. При выборе между Superpowers и другими методологиями в том же проекте — [Сравнение с другими подходами](Сравнение%20с%20другими%20подходами.md).

## Статус документации

| Поле              | Значение                                                                                  |
| ----------------- | ----------------------------------------------------------------------------------------- |
| Мануал            | локальный, ветка `docs/superpowers-manual`                                                |
| Сверка с upstream | при обновлении плагина в marketplace — перечитать README, RELEASE-NOTES, изменённые SKILL |
| План мета         | [План мануала Superpowers](План%20мануала%20Superpowers.md)                               |
