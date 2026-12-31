# План мануала Superpowers

**Назначение:** метадокумент для ИИ и человека. Задаёт структуру будущего мануала по [obra/superpowers](https://github.com/obra/superpowers), порядок написания, источники upstream и критерии готовности. Полный мануал создаётся **отдельным проходом** по этому плану; это не дословный перевод README.

**Каталог мануала:** `src/AI/Superpowers/`  
**Git-ветка (этот репозиторий):** `docs/superpowers-manual` — все файлы мануала и правки плана в рамках работы над мануалом только в этой ветке (см. [Git-ветка для мануала](#git-ветка-для-мануала))  
**Upstream:** https://github.com/obra/superpowers  
**Лицензия upstream:** MIT

## Содержание

- [Содержание](#содержание)
- [Инструкция для ИИ-исполнителя](#инструкция-для-ии-исполнителя)
- [Git-ветка для мануала](#git-ветка-для-мануала)
  - [Перед первым файлом мануала](#перед-первым-файлом-мануала)
  - [Во время работы](#во-время-работы)
  - [Если план уже лежит в `main`](#если-план-уже-лежит-в-main)
- [Целевая структура каталога](#целевая-структура-каталога)
- [Файлы: содержание по разделам](#файлы-содержание-по-разделам)
  - [Superpowers.md](#superpowersmd)
  - [Установка Superpowers.md](#установка-superpowersmd)
  - [Установка на другие harness.md](#установка-на-другие-harnessmd)
  - [Процесс работы с Superpowers.md](#процесс-работы-с-superpowersmd)
  - [Система skills.md](#система-skillsmd)
  - [Git и worktrees.md](#git-и-worktreesmd)
  - [Тестирование и отладка.md](#тестирование-и-отладкаmd)
  - [Код-ревью.md](#код-ревьюmd)
  - [Исполнение планов.md](#исполнение-плановmd)
  - [Справочник skills.md](#справочник-skillsmd)
  - [Восстановление и диагностика.md](#восстановление-и-диагностикаmd)
  - [Сравнение с другими подходами.md](#сравнение-с-другими-подходамиmd)
- [Порядок написания мануала](#порядок-написания-мануала)
- [Критерии готовности мануала](#критерии-готовности-мануала)
- [Источники upstream (чеклист чтения)](#источники-upstream-чеклист-чтения)
- [Статус](#статус)

---

## Инструкция для ИИ-исполнителя

| Правило            | Детали                                                                                                                                                                                                                                                                               |
| ------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| Язык               | Русский; имена **skills**, команд harness, пути и идентификаторы upstream — как в оригинале                                                                                                                                                                                          |
| Разметка           | `docs/common/markdown-conventions.md`; после существенных правок — `pnpm run format`                                                                                                                                                                                                 |
| Стиль hub-файлов   | Ориентир: [OpenSpec.md](../OpenSpec/OpenSpec.md), [GSD (Get Shit Done).md](<../GSD%20(Get%20Shit%20Done)/GSD%20(Get%20Shit%20Done).md>) — «Содержание», «Общая информация», «См. также», «Применение», при необходимости «Статус документации»                                       |
| Upstream           | Смысл из `README.md`, `AGENTS.md`, `skills/*/SKILL.md`, `docs/`, релевантные фрагменты `RELEASE-NOTES.md`; **не** копировать целиком тексты SKILL                                                                                                                                    |
| Локальный контекст | В файле сравнения — материалы этого репозитория: [Memory Bank System](../Memory%20Bank%20System/Memory%20Bank%20System.md), [GSD](<../GSD%20(Get%20Shit%20Done)/GSD%20(Get%20Shit%20Done).md>), [OpenSpec](../OpenSpec/OpenSpec.md); фокус на выборе и сочетании, не на «лучше/хуже» |
| Cursor             | Установка и проверка — **первый класс**; остальные harness — обзорно + ссылки на README                                                                                                                                                                                              |
| Правила этого repo | Локальный [`AGENTS.md`](../../../AGENTS.md) (подтверждение правок, Git) относится к **репозиторию заметок**. В мануале явно разделить: правила coding-проекта с Superpowers vs правила `inf.notes.!`                                                                                 |
| Git                | Создание и все правки мануала — только в ветке `docs/superpowers-manual`; см. [Git-ветка для мануала](#git-ветка-для-мануала). `git add` / `commit` / `push` — **только по явному указанию пользователя** ([`AGENTS.md`](../../../AGENTS.md))                                        |

**Что такое Superpowers (для ориентации исполнителя):** методология разработки с coding-агентами на базе composable **skills** и bootstrap (`using-superpowers`). Агент не начинает с кода: уточняет намерение → дизайн → план с путями и проверками → изоляция (worktree) → исполнение (subagents или inline) с TDD → код-ревью → завершение ветки. Skills срабатывают автоматически; workflow обязательный, не рекомендация.

**Проверка установки (включить в «Установка»):** новая сессия агента → запрос вроде «сделай react todo list» → до написания кода должен активироваться skill **brainstorming** (по материалам upstream для Cursor и др. harness).

---

## Git-ветка для мануала

Работа над полным мануалом (все `.md` в `src/AI/Superpowers/`, кроме мета-обновлений плана по согласованию) ведётся в **отдельной ветке** этого репозитория заметок, чтобы не смешивать с `main` до готовности.

**Имя ветки:** `docs/superpowers-manual`  
**База:** `main` ([`docs/project/README.md` → Git](../../../docs/project/README.md#workflow) — основная линия `main`)

### Перед первым файлом мануала

Исполнитель (ИИ или человек) **обязан**:

1. Убедиться, что локальный `main` актуален (`git fetch`, при необходимости `git pull` — по согласованию с пользователем).
2. Создать ветку от `main` и переключиться на неё:

```powershell
git checkout main
git pull
git checkout -b docs/superpowers-manual
```

3. Проверить текущую ветку: `git branch --show-current` → ожидается `docs/superpowers-manual`.

Если ветка **уже существует** локально или на remote — не пересоздавать: `git checkout docs/superpowers-manual` и продолжить с шага «Порядок написания».

### Во время работы

- Все коммиты мануала — **только** в `docs/superpowers-manual`.
- Не коммитить в `main` файлы мануала до merge (через `/git-merge-to` или по инструкции пользователя).
- Слияние в `main` — **вне** этого плана; после выполнения [критериев готовности](#критерии-готовности-мануала) и по запросу пользователя.

### Если план уже лежит в `main`

Файл `План мануала Superpowers.md` мог попасть в `main` до создания ветки. Дальнейшие правки плана в рамках той же задачи — тоже в `docs/superpowers-manual` (при необходимости перенести изменения cherry-pick или повторить правки в ветке).

---

## Целевая структура каталога

```text
src/AI/Superpowers/
├── План мануала Superpowers.md     ← этот файл (мета)
├── Superpowers.md                    ← главный индекс (точка входа)
├── Установка Superpowers.md          ← Cursor, обновление, телеметрия
├── Установка на другие harness.md    ← сводная таблица harness
├── Процесс работы с Superpowers.md   ← сквозной workflow
├── Система skills.md                 ← устройство skills, bootstrap, триггеры
├── Git и worktrees.md                ← using-git-worktrees, finishing branch
├── Тестирование и отладка.md         ← TDD, systematic-debugging, verification
├── Код-ревью.md                      ← requesting / receiving code review
├── Исполнение планов.md              ← subagent-driven vs executing-plans, parallel
├── Справочник skills.md              ← таблица 15 skills + ссылки upstream
├── Восстановление и диагностика.md   ← diagnosing-superpowers
└── Сравнение с другими подходами.md  ← Memory Bank / GSD / OpenSpec
```

**Оценка объёма:** около 12 файлов (без плана); ориентир 150–250 строк на крупный файл, 40–120 на справочник и таблицы.

---

## Файлы: содержание по разделам

Ниже — **обязательные секции** (как минимум `##`) для каждого будущего файла. Подсекции `###` можно добавлять по смыслу upstream.

### Superpowers.md

- Содержание (якорные ссылки)
- Общая информация: репозиторий, MIT, [Prime Radiant](https://primeradiant.com), Discord, issues, анонсы релизов
- Определение: методология + библиотека skills для harness
- Философия: TDD, YAGNI, DRY, evidence over claims, systematic process (по README, своими словами)
- Как это работает (кратко): цепочка «намерение → дизайн → план → исполнение → ревью → завершение»
- Карта файлов мануала (ссылки на все `.md` в этой папке)
- Таблица «когда уместен Superpowers»
- См. также (upstream README, [release announcement](https://blog.fsck.com/2025/10/09/superpowers/), skill `writing-skills`)
- Применение
- Статус документации (локальный мануал; сверка с upstream при обновлении плагина)

### Установка Superpowers.md

- Предусловия
- **Cursor:** `/add-plugin superpowers`, поиск в marketplace; переустановка как обновление
- Что устанавливается: skills, интеграция плагина (обзор `.cursor-plugin/` без избыточной внутренности)
- Обновление (зависимость от harness; для Cursor — marketplace / плагин)
- Телеметрия visual companion: `SUPERPOWERS_DISABLE_TELEMETRY`; совместимость с `DISABLE_TELEMETRY` / `CLAUDE_CODE_DISABLE_NONESSENTIAL_TRAFFIC` Claude Code
- Проверка работоспособности (чеклист + тестовый промпт)
- Enterprise / commercial support (кратко: sales@primeradiant.com)

### Установка на другие harness.md

- Вводная: **отдельная установка на каждый harness**, если используете несколько
- Таблица: harness → команда установки → ссылка на раздел [README](https://github.com/obra/superpowers/blob/main/README.md) или `docs/README.*.md`
- Покрыть по README: Claude Code, Antigravity, Codex App/CLI, Devin, Factory Droid, Gemini CLI, GitHub Copilot CLI, Grok Build CLI, Kimi Code, OpenCode, Pi, Qwen Code, Hermes Agent, Muse
- Особые случаи:
  - OpenCode — `INSTALL.md` по raw URL из README
  - Pi — bootstrap на каждый запрос провайдера
  - Hermes — нет post-compaction hook; после длинной compaction — новая сессия
- Не дублировать README построчно

### Процесс работы с Superpowers.md

- Введение; ссылка на [Superpowers.md](Superpowers.md) и [Установка Superpowers.md](Установка%20Superpowers.md)
- Предварительные условия
- Цикл в одном взгляде — **mermaid** (обязательно):

```mermaid
flowchart LR
  brainstorm["brainstorming<br/>намерение и дизайн"]
  plan["writing-plans<br/>план с путями и проверками"]
  wt["using-git-worktrees<br/>изоляция и baseline"]
  exec["subagent-driven-development<br/>или executing-plans"]
  tdd["test-driven-development<br/>RED-GREEN-REFACTOR"]
  review["requesting-code-review"]
  finish["finishing-a-development-branch"]
  brainstorm --> plan --> wt --> exec
  exec --> tdd
  exec --> review
  review --> finish
```

- Детальное описание шагов (по одному на skill цикла): триггер, роль пользователя, типичные артефакты в репозитории (design doc, plan — по SKILL, без полного переноса)
- Развилка **subagent-driven-development** vs **executing-plans** (тщательность vs стоимость токенов)
- Место **dispatching-parallel-agents** в цикле
- Сценарии: мелкая правка, новая фича, brownfield
- Связь с Git (ветка, worktree, merge/PR)
- Рекомендации пользователю (формулировки запросов, точки согласования)

### Система skills.md

- Понятия: skill, `SKILL.md`, reference-файлы внутри skill, mandatory workflow
- **using-superpowers** — вход и проверка релевантных skills перед задачей
- Механика триггеров (описания skills, hooks `SessionStart` где применимо — Cursor, Muse и др.)
- Структура upstream: `skills/`, `.agents/`, `hooks/`, harness-специфичные каталоги `.cursor-plugin/` и аналоги
- **writing-skills** — для авторов и форков (кратко + ссылка на upstream)
- Что пользователю обычно **не** нужно вызывать вручную vs когда явная фраза уместна

### Git и worktrees.md

- **using-git-worktrees:** ветка, setup проекта, чистый тестовый baseline
- **finishing-a-development-branch:** тесты, опции merge / PR / оставить ветку, cleanup worktree
- Связь с планом (`writing-plans`) и режимами исполнения
- Типичные ошибки и ограничения

### Тестирование и отладка.md

- **test-driven-development:** RED-GREEN-REFACTOR, удаление кода без тестов; reference `writing-good-tests.md`
- **systematic-debugging:** 4 фазы, root-cause-tracing, defense-in-depth, condition-based-waiting
- **verification-before-completion:** перед заявлением «готово»
- Таблица «симптом → какой skill ожидать»

### Код-ревью.md

- **requesting-code-review:** ветка, milestone, pre-merge; severity; critical blockers
- **receiving-code-review:** ответ на замечания, итерации
- Связь с implementation plan и критериями готовности задач

### Исполнение планов.md

- **writing-plans:** формат задач (точные пути файлов, шаги верификации)
- **subagent-driven-development:** subagent на задачу, review после каждой (spec + quality)
- **executing-plans:** реализация в одной сессии, один финальный review
- **dispatching-parallel-agents:** параллельные потоки задач
- Сравнительная таблица режимов исполнения (аналогично по духу таблицам в [GSD](<../GSD%20(Get%20Shit%20Done)/GSD%20(Get%20Shit%20Done).md>))

### Справочник skills.md

Единая таблица всех skills (группы **Testing**, **Debugging**, **Collaboration**, **Meta** по README):

| Поле в таблице     | Содержание                                 |
| ------------------ | ------------------------------------------ |
| Skill (id)         | Имя каталога в `skills/`                   |
| Группа             | Testing / Debugging / Collaboration / Meta |
| Когда активируется | Кратко, по SKILL                           |
| Ключевой результат | Что остаётся в репо или в процессе         |
| Upstream           | Ссылка на `skills/<name>/SKILL.md`         |

**Полный список (15):**

- brainstorming
- writing-plans
- using-git-worktrees
- subagent-driven-development
- executing-plans
- test-driven-development
- requesting-code-review
- receiving-code-review
- dispatching-parallel-agents
- finishing-a-development-branch
- systematic-debugging
- verification-before-completion
- diagnosing-superpowers
- using-superpowers
- writing-skills

Под таблицей — по каждому skill **5–10 строк** пояснения на русском (не копипаст SKILL).

### Восстановление и диагностика.md

- Когда вызывать **diagnosing-superpowers** (фразы из README)
- Симптомы: skill срабатывает лишний раз / молчит / игнор плана / повтор работы / избыточные токены
- Hermes: потеря bootstrap после compaction
- Экспорт scrubbed bundle, оформление issue
- Локальный чеклист: версия плагина, новая сессия, отключение телеметрии при необходимости

### Сравнение с другими подходами.md

Таблица (минимум):

| Подход             | Где в `src/AI`         | Чем похож на Superpowers               | Чем отличается                                                | Совместимость |
| ------------------ | ---------------------- | -------------------------------------- | ------------------------------------------------------------- | ------------- |
| Memory Bank System | `Memory Bank System/`  | Структурированный цикл, slash-команды  | `memory-bank/` и `.cursor/commands/` vs plugin skills         | …             |
| GSD (open-gsd)     | `GSD (Get Shit Done)/` | План, subagents, worktrees, ship       | Core/Pi и `.planning/` / `.gsd/` vs единый plugin Superpowers | …             |
| OpenSpec           | `OpenSpec/`            | Согласование до кода, артефакты в repo | `openspec/changes/`, delta-specs vs skills workflow           | …             |

- Рекомендации: только Superpowers; Superpowers + другой подход в разных проектах; риск конфликтующих инструкций в одном репозитории
- Ссылка на раздел «Обнаружение конфликтов правил» в локальном `AGENTS.md` (как метафора для coding-проектов)

---

## Порядок написания мануала

0. [Git-ветка для мануала](#git-ветка-для-мануала) — создать `docs/superpowers-manual` от `main`, работать только в ней
1. [Superpowers.md](Superpowers.md) — скелет, карта ссылок (файлы-заглушки допустимы одной строкой «в работе», затем заполнить)
2. [Установка Superpowers.md](Установка%20Superpowers.md)
3. [Процесс работы с Superpowers.md](Процесс%20работы%20с%20Superpowers.md)
4. [Система skills.md](Система%20skills.md) + [Справочник skills.md](Справочник%20skills.md)
5. [Исполнение планов.md](Исполнение%20планов.md), [Git и worktrees.md](Git%20и%20worktrees.md)
6. [Тестирование и отладка.md](Тестирование%20и%20отладка.md), [Код-ревью.md](Код-ревью.md)
7. [Восстановление и диагностика.md](Восстановление%20и%20диагностика.md)
8. [Установка на другие harness.md](Установка%20на%20другие%20harness.md)
9. [Сравнение с другими подходами.md](Сравнение%20с%20другими%20подходами.md)
10. Обновить индекс в Superpowers.md; `pnpm run format`; проверить относительные ссылки и превью mermaid

---

## Критерии готовности мануала

- [x] Все файлы из [целевой структуры](#целевая-структура-каталога) существуют и связаны из `Superpowers.md`
- [x] Не менее двух mermaid-диаграмм (цикл в «Процесс…» + по желанию триггеры skills в «Система skills»)
- [x] Установка Cursor проверяема по чеклисту в «Установка…»
- [x] Все 15 skills описаны в справочнике со ссылками на upstream `SKILL.md`
- [x] Есть сравнение с Memory Bank, GSD, OpenSpec в контексте этого репозитория заметок
- [x] Явно разведены правила `inf.notes.!` и правила проекта с Superpowers
- [x] Выполнен `pnpm run format` после правок `.md`
- [x] Вся работа выполнена в ветке `docs/superpowers-manual` (не в `main`)

---

## Источники upstream (чеклист чтения)

Перед написанием или обновлением мануала перечитать с диска / raw GitHub (актуальная ветка `main`):

- [README.md](https://github.com/obra/superpowers/blob/main/README.md) — установка, workflow, список skills, телеметрия
- [AGENTS.md](https://github.com/obra/superpowers/blob/main/AGENTS.md) — поведение в репозитории Superpowers
- Каждый `skills/<name>/SKILL.md` из списка выше
- [docs/](https://github.com/obra/superpowers/tree/main/docs) — harness-специфичные README (Kimi, OpenCode и др.)
- [RELEASE-NOTES.md](https://github.com/obra/superpowers/blob/main/RELEASE-NOTES.md) — при обновлении версии плагина (выборочно)
- При необходимости: `hooks/`, `.cursor-plugin/` — только для разделов «Установка» и «Система skills»

---

## Статус

| Поле          | Значение                                                                                             |
| ------------- | ---------------------------------------------------------------------------------------------------- |
| План          | утверждён пользователем (декабрь 2026)                                                               |
| Git-ветка     | `docs/superpowers-manual` — активна, мануал создан в ветке                                           |
| Файлы мануала | **созданы** (декабрь 2026): индекс + 11 разделов по [целевой структуре](#целевая-структура-каталога) |
| Исполнитель   | ИИ по запросу пользователя; merge в `main` — по запросу пользователя                                 |
