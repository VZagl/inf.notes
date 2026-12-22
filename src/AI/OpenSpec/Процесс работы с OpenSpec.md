# Процесс работы с OpenSpec

## Содержание

- [Содержание](#содержание)
- [Введение](#введение)
- [Предварительные условия](#предварительные-условия)
- [Цикл в одном взгляде](#цикл-в-одном-взгляде)
  - [Живой черновик (дневник change)](#живой-черновик-дневник-change)
- [Роутер `/openspec`](#роутер-openspec)
- [Шаг 1: Explore](#шаг-1-explore)
  - [Пустой проект](#пустой-проект)
- [Шаг 2: Propose](#шаг-2-propose)
- [Шаг 3: Review (ревью плана)](#шаг-3-review-ревью-плана)
- [Шаг 4: Apply](#шаг-4-apply)
- [Шаг 5: Archive](#шаг-5-archive)
  - [Хранение archive](#хранение-archive)
- [Дополнительные workflow](#дополнительные-workflow)
- [CLI во время работы](#cli-во-время-работы)
- [Сценарии](#сценарии)
  - [Пример: тёмная тема (как в README OpenSpec)](#пример-тёмная-тема-как-в-readme-openspec)
  - [Уже знаете, что строить](#уже-знаете-что-строить)
  - [Несколько мелких изменений](#несколько-мелких-изменений)
  - [Brownfield](#brownfield)
- [Рекомендации](#рекомендации)
- [Связь с Git](#связь-с-git)
- [Дополнительные ресурсы](#дополнительные-ресурсы)

---

## Введение

Этот документ описывает **рабочий цикл OpenSpec** в проекте с инициализацией (`openspec init`) и интеграцией с **Cursor**. Те же шаги выполняются и обычными фразами в чате; skills задают предсказуемое поведение агента.

Обзор терминов и структуры каталогов: [OpenSpec.md](OpenSpec.md). Установка: [Установка OpenSpec](Установка%20OpenSpec.md).

Официальный walkthrough: [Quickstart](https://openspec.dev/docs/quickstart).

## Предварительные условия

- CLI установлен (`openspec --version`).
- В корне проекта выполнена настройка OpenSpec (один раз **`/ops-init`** — см. [живой черновик](#живой-черновик-дневник-change)): `openspec/config.yaml`, каталоги `openspec/specs/`, `openspec/changes/`.
- Skills доступны агенту (глобально или в `.agents/skills/`), Cursor перезапускали после `init` / `update`.

## Цикл в одном взгляде

```mermaid
flowchart LR
  explore["1 · Explore<br/>обсудить идею"]
  propose["2 · Propose<br/>черновик плана"]
  review["3 · Review<br/>исправить план"]
  apply["4 · Apply<br/>код по tasks.md"]
  archive["5 · Archive<br/>обновить specs/"]
  explore --> propose --> review --> apply --> archive
  archive -.->|следующая фича| explore
```

| Шаг     | Код ещё не пишется?        | Главный результат                                 |
| ------- | -------------------------- | ------------------------------------------------- |
| Explore | Да (режим «только думать») | Понимание scope и вариантов                       |
| Propose | Да                         | Папка `openspec/changes/<name>/` с артефактами    |
| Review  | Да                         | Согласованные `proposal.md`, `specs/`, `tasks.md` |
| Apply   | Нет                        | Код + отмеченные задачи в `tasks.md`              |
| Archive | —                          | Актуальные `openspec/specs/` + папка в `archive/` |

Стрелки на схеме — **порядок шагов в репозитории**, а не требование вести весь цикл в одном чате. Explore, propose и review можно вести в одном или нескольких чатах: опора на файлы в `openspec/changes/<имя>/`, а не на историю диалога. Перед **Apply** лучше **новый чат** со свежим контекстом ([Quickstart](https://openspec.dev/docs/quickstart)). Для длинных обсуждений без потери договорённостей используйте **живой черновик** на диске (подраздел ниже).

### Живой черновик (дневник change)

**Идея:** на этапах **explore, propose и review** агент ведёт файл-**дневник** в папке change. История чата может сжаться; дневник на диске — нет. **На apply journal не используют:** прогресс реализации в OpenSpec ведёт только **`tasks.md`** (чекбоксы `- [ ]` / `- [x]`); CLI и skill apply читают их через `openspec instructions apply` — отдельного «журнала разработки» в схеме нет. Дублировать ход work в journal на apply — лишние токены без пользы.

**Файл:** `openspec/changes/<имя-change>/journal.md`  
**Когда появляется:** сразу после создания change — `openspec new change <имя>` (можно до первого сообщения explore). Имя change в **kebab-case**, одно на всю цепочку до archive.

**Рекомендуемая структура `journal.md`:**

```markdown
# Journal: <имя-change>

**Фаза:** explore | propose | review  
**Обновлено:** YYYY-MM-DD

## Цель

Одна-две фразы: зачем этот change.

## Решения (актуальные)

Только действующие договорённости; при отмене — удалять пункт, не копить противоречия.

## Открытые вопросы

## Вне scope

## Заметки

Краткие отсылки к коду, файлам, ограничениям (без простыней из чата).
```

Устаревшее **убирать**, не копить противоречия. После ревью источник правды — **`specs/`**; дневник приводят в соответствие.

**Настройка (один раз на проект):** в Cursor выполните **`/ops-init`**. Команда при необходимости запускает `openspec init`, создаёт или дополняет `openspec/config.yaml` правилами ведения journal (OpenSpec передаёт агенту **только** config). Файл команды: [ops-init.md](ops-init.md) — скопируйте в `.cursor/commands/ops-init.md` репозитория или в `%USERPROFILE%\.cursor\commands\` для всех проектов (см. начало `ops-init.md`).

**Кратко по фазам:** explore / propose / review — обновлять journal после подтверждённых решений и правок артефактов; новый чат **до apply** — `journal.md` и `openspec status --change <имя>`. **Apply и дальше** — только `tasks.md`, `specs/`, `design.md` по необходимости; journal **не читать и не писать**. С `proposal.md` длинные тексты в journal не дублировать; после archive journal остаётся в `archive/` как история планирования.

## Роутер `/openspec`

Skill **`openspec`** — единая точка входа: можно не запоминать все имена workflow.

Примеры в чате Cursor:

```text
/openspec что делать дальше по change add-rate-limiting?
/openspec как заставить proposals всегда перечислять out of scope?
/openspec доделай tasks для add-rate-limiting и заархивируй change
```

Роутер смотрит состояние проекта и либо отвечает сам, либо делегирует нужному skill. Если workflow не установлен (другой профиль), подскажет, что добавить через `openspec config profile` и `openspec update`.

## Шаг 1: Explore

**Цель:** прояснить проблему, варианты и границы **без** кода и без полного плана. Дневник `journal.md` — см. [живой черновик](#живой-черновик-дневник-change) (нужен `/ops-init`).

В Cursor:

```text
/openspec-explore
```

или:

```text
Помоги разобраться, как в этом приложении лучше сделать rate limiting.
```

Поведение explore:

- агент изучает репозиторий, задаёт уточняющие вопросы;
- **не пишет код**;
- по умолчанию не создаёт файлы change, пока вы не попросите зафиксировать выводы.

Оставайтесь в explore, пока идея не «соберётся». Переход к плану:

```text
Предложи change по тому, что мы только что обсудили.
```

Это запускает propose с переносом контекста из explore. Если идея уже ясна, explore можно пропустить.

### Пустой проект

Допустимо начать без выбранного стека. Пример из quickstart:

```text
Помоги спроектировать трекер задач с нуля — стек ещё не выбран.
Сравни варианты и предложи первое поведение для реализации.
```

После выбора направления — propose на **один** небольшой change; архитектурные решения можно уточнять в следующих циклах.

## Шаг 2: Propose

**Цель:** превратить идею в **ревьюируемый план** в файлах.

В Cursor:

```text
/openspec-propose add-rate-limiting
```

или:

```text
Предложи change: добавить rate limiting для публичного API.
```

Агент создаёт каталог:

```text
openspec/changes/add-rate-limiting/
├── proposal.md
├── specs/
├── design.md      если change нетривиален технически
└── tasks.md
```

На этом шаге **код в репозитории не обязателен**. Skill propose останавливается на артефактах.

Если нужен пошаговый режим (не всё сразу), в профиле `custom` доступны `openspec-new`, `openspec-continue`, `openspec-ff` — см. [Profiles](https://openspec.dev/docs/profiles).

## Шаг 3: Review (ревью плана)

**Цель:** исправить план, пока правки дешёвые — это текст, а не откат кода.

Порядок чтения:

1. **`proposal.md`** — правильная ли проблема и размер change?
2. **`specs/`** — приемлемы ли формулировки «готово» (requirements и scenarios)?
3. **`tasks.md`** — покрывает ли список задач спеки без лишней работы?
4. **`design.md`** — согласны ли с техническими решениями (если файл есть)?

Исправления:

- **вручную** в любом редакторе (файлы — обычный Markdown);
- **через агента:** «в спеках нет случая без аутентификации» — skill update-change пересоберёт артефакты.

```text
/openspec-update-change add-rate-limiting
```

Не переходите к Apply, пока вы бы не приняли спеки как Definition of Done.

## Шаг 4: Apply

**Цель:** реализовать change по `tasks.md`.

Единственный журнал прогресса на этом шаге — **`tasks.md`**: apply отмечает чекбоксы по мере работы; продолжение в новом чате — с первой незакрытой задачи в этом файле ([Quickstart](https://openspec.dev/docs/quickstart)). **`journal.md` на apply не нужен** (не подмешивать в контекст и не обновлять).

Рекомендуется **новый чат** (чистое контекстное окно) — implementation лучше идёт без мусора от explore/propose и без дневника планирования.

В Cursor:

```text
/openspec-apply-change add-rate-limiting
```

или:

```text
Примени change add-rate-limiting.
```

Агент:

- читает папку change;
- выполняет пункты `tasks.md` по порядку;
- отмечает `- [x]` по мере готовности.

Если сессию прервали:

```text
Продолжи apply для add-rate-limiting с первой незакрытой задачи.
```

Если в ходе кодирования выяснилось, что план неверен — правьте артефакты (шаг 3) и снова apply; прогресс хранится только в чекбоксах `tasks.md`.

Опционально перед merge: профиль с **`openspec-verify-change`** — проверка соответствия реализации артефактам.

## Шаг 5: Archive

**Цель:**

1. перенести требования из delta-спек change в **`openspec/specs/`** (источник правды о системе);
2. переместить папку change в **`openspec/changes/archive/<дата>-<name>/`**.

Когда все задачи в `tasks.md` отмечены:

```text
/openspec-archive-change add-rate-limiting
```

или:

```text
Заархивируй change add-rate-limiting.
```

После архивации:

- в `specs/` появляются или обновляются capability-файлы;
- в `changes/` остаются только активные работы;
- в `archive/` лежит полная история proposal, tasks и delta.

**Git:** имеет смысл коммитить change вместе с кодом; порядок коммитов остаётся на усмотрение команды.

### Хранение archive

- **Оставить всю папку** — самодостаточная запись в текущем checkout.
- **Удалить только `specs/` внутри archive** — если история delta нужна только в git; перед удалением закоммитьте archive.
- **Удалить всю папку archive для change** — если proposal/tasks в checkout не нужны; `openspec/specs/` не пострадает, но локальная валидация archived change может не найти папку.

Подробности: [Quickstart → Keep or prune archived changes](https://openspec.dev/docs/quickstart).

## Дополнительные workflow

| Skill                          | Когда использовать                                         |
| ------------------------------ | ---------------------------------------------------------- |
| `openspec-update-change`       | План устарел до или после частичного apply                 |
| `openspec-sync-specs`          | Влить delta в `specs/` **без** архивации (редкий сценарий) |
| `openspec-verify-change`       | Проверить код против спек перед archive (профиль `custom`) |
| `openspec-bulk-archive-change` | Заархивировать несколько changes                           |
| `openspec-onboard`             | Обучение: один реальный change под руководством skill      |

Переключение набора: `openspec config profile` → `openspec update`.

## CLI во время работы

Агент чаще вызывает workflow через skills; разработчик может проверять состояние в терминале:

```powershell
openspec view
openspec list
openspec list --specs
openspec show add-rate-limiting
openspec status --change add-rate-limiting
openspec validate
openspec archive add-rate-limiting
```

`validate` полезен перед archive и в CI. Справочник: [CLI](https://openspec.dev/docs/cli).

## Сценарии

### Пример: тёмная тема (как в README OpenSpec)

1. Explore (по желанию): как устроены стили, нужен ли новый пакет.
2. Propose: `add-dark-mode` → proposal, specs (переключение темы, system preference), design (CSS variables), tasks.
3. Review: проверить сценарии WHEN/THEN.
4. Apply: новый чат, `/openspec-apply-change add-dark-mode`.
5. Archive: обновить `specs/`, перенести change в archive.

### Уже знаете, что строить

Пропустите explore:

```text
/openspec-propose добавить экспорт заметок в Markdown
```

### Несколько мелких изменений

Предпочтительнее **несколько коротких changes**, чем один огромный propose — проще ревью и archive.

### Brownfield

Explore и propose опираются на существующий код; спеки описывают **дельту** (ADDED/MODIFIED/REMOVED), а не весь продукт целиком.

## Рекомендации

**Контекст:** перед apply начните новый чат; по возможности не смешивайте длинное исследование кода и массовую правку файлов в одной сессии.

**Модели:** upstream рекомендует сильные reasoning-модели и для планирования, и для реализации; для propose/review качество спек заметнее, чем скорость.

**Правки плана:** дешевле менять Markdown до apply, чем переписывать код после «договорились в чате, но не в spec».

**Профиль core:** для ежедневной работы достаточно explore → propose → apply → archive; verify и пошаговые `new`/`continue` — по необходимости.

**Конфиг:** вынесите стек, тестовые требования и стиль задач в `openspec/config.yaml`, чтобы не повторять их в каждом чате — см. [Customize](https://openspec.dev/docs/customize).

## Связь с Git

OpenSpec не заменяет git workflow:

- ветки, PR и code review — как принято в команде;
- типичный коммит включает код и изменения в `openspec/changes/<name>/` до archive;
- после archive — коммит обновлённых `openspec/specs/` и папки в `archive/`.

Спеки и archive читаются без CLI; OpenSpec нужен для skills, validate и удобной архивации.

## Дополнительные ресурсы

- [OpenSpec.md](OpenSpec.md)
- [Установка OpenSpec](Установка%20OpenSpec.md)
- [Quickstart](https://openspec.dev/docs/quickstart)
- [Stores](Stores/Stores.md) — общий planning-репозиторий для нескольких проектов (beta); официально: [Stores](https://openspec.dev/docs/stores)
- [Community](https://openspec.dev/docs/community) — примеры схем и проектов
