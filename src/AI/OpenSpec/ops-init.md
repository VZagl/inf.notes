# ops-init — инициализация OpenSpec и журнала change

**Назначение:** по вызову `/ops-init` подготовить проект к OpenSpec: при необходимости выполнить `openspec init`, создать или **объединить** `openspec/config.yaml` с правилами **живого черновика** (`journal.md` в папке change). Показать план и diff, записать файлы только после подтверждения пользователя.

**Источники (только переносимые):** [Installation](https://openspec.dev/docs/installation), [Set up your project](https://openspec.dev/docs/setup), [Project configuration](https://openspec.dev/docs/project-config), [Quickstart](https://openspec.dev/docs/quickstart); в **целевом** репозитории — `AGENTS.md` и `docs/project/` (если есть). Этот файл **самодостаточен**: другие markdown-мануалы для выполнения команды не нужны.

**Установка команды в Cursor (один раз):**

- **В проект:** скопировать этот файл в `<корень-репозитория>/.cursor/commands/ops-init.md` → в чате `/ops-init`.
- **Глобально (все проекты):** скопировать в `%USERPROFILE%\.cursor\commands\ops-init.md` (Windows) или `~/.cursor/commands/ops-init.md` (macOS/Linux). Перезапустить Cursor, если команда не появилась.

---

## Алгоритм для агента

### Шаг 0. Проверки

1. Убедиться, что CLI доступен: `openspec --version`. Если нет — описать установку из [Installation](https://openspec.dev/docs/installation) (для Windows: `irm https://openspec.dev/cli/install.ps1 | iex`) и **остановиться**, пока пользователь не установит CLI.
2. Рабочая директория — **корень целевого git-репозитория** (не вложенная папка).
3. Прочитать `AGENTS.md`, `docs/project/README.md` (если есть), существующий `openspec/config.yaml` (если есть).

### Шаг 1. OpenSpec в проекте

1. Выполнить `openspec list --json` (или проверить наличие `openspec/config.yaml`).
2. **Если OpenSpec ещё не инициализирован** (нет `openspec/` или нет `openspec/config.yaml`):
   - Предложить: `openspec init --tools cursor` (или инструменты по согласованию с пользователем).
   - Выполнить **только после подтверждения** (установка меняет проект).
3. **Если уже инициализирован** — не вызывать `init` повторно без запроса; при устаревших skills предложить `openspec update` после правки config.

### Шаг 2. Собрать целевой `openspec/config.yaml`

**Принцип:** merge, не затирать. Сохранить существующие `schema`, `store`, `references`, `context`, `rules`, `operations`, `lifecycle`. Не менять `schema` / `store` без явной просьбы.

**Журнал change:** файл `openspec/changes/<имя>/journal.md` на фазы explore, propose, review. Структура:

- Заголовок `Journal: <имя>`
- Метаданные: **Фаза** (`explore` | `propose` | `review`), **Обновлено** (YYYY-MM-DD)
- Секции: **Цель**, **Решения (актуальные)**, **Открытые вопросы**, **Вне scope**, **Заметки** (кратко, без простыней из чата)

**Поведение агента (должно оказаться в config):**

| Область                                      | Куда в yaml                                                    | Содержание                                                                                                                                                                                                                                                  |
| -------------------------------------------- | -------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Explore, propose, review; новый чат до apply | `context`                                                      | Путь journal; обновлять после явного подтверждения решений; перед длинным ответом и перед сменой чата; при новом чате до apply — читать journal и `openspec status --change <имя>`; устаревшее **удалять**; при конфликте с `specs/` приоритет у **specs/** |
| Apply и далее                                | `context`                                                      | **Не читать и не обновлять** journal; прогресс только в `tasks.md` (чекбоксы), как в OpenSpec apply                                                                                                                                                         |
| Создание proposal, specs, design, tasks      | `rules.proposal`, `rules.specs`, `rules.design`, `rules.tasks` | Перед записью артефакта читать journal; после записи синхронизировать journal; не дублировать длинные тексты артефактов в journal                                                                                                                           |

**Эталон правил journal** (влить в config, слив с уже существующими строками `context` / `rules`):

```yaml
context: |
  Журнал change: openspec/changes/<имя>/journal.md (explore, propose, review).
  Структура journal: Journal, Фаза, Обновлено (YYYY-MM-DD), Цель, Решения (актуальные), Открытые вопросы, Вне scope, Заметки.
  Устаревшее из journal удалять; отменённое решение убрать из Решения; закрытый вопрос убрать из Открытые вопросы.
  Нет папки change — предложить openspec new change <kebab-name>, создать journal.md с Целью.
  После явного подтверждения пользователя — в том же ответе обновить journal.md; не копировать весь диалог.
  Перед длинным ответом при активном change — сначала journal.md, затем кратко в чате.
  Новый чат: сначала journal.md и openspec status --change <имя>; не опираться на summary старого чата.
  При расхождении journal и specs/ источник правды — specs/.
  На apply и после: journal не читать и не обновлять; прогресс реализации только в tasks.md (чекбоксы).

rules:
  proposal:
    - Перед созданием или правкой proposal.md прочитать journal.md того же change.
    - После proposal.md обновить journal (Фаза propose), убрать отвергнутые гипотезы.
  specs:
    - Перед delta-спеками прочитать journal.md и proposal.md.
    - После specs/ синхронизировать journal; детали — «см. specs/».
  design:
    - Перед design.md прочитать journal.md; после записи обновить journal.
  tasks:
    - Перед tasks.md прочитать journal.md и specs/.
    - После tasks.md: Фаза review в journal; не противоречить specs/ и tasks.md перед apply.
```

- Язык пунктов `context` / `rules` — как в `AGENTS.md` **целевого** репозитория; если файла нет — согласовать с пользователем (часто русский для команды, английский для артефактов в OSS).
- Держать блоки компактными: факты о стеке — в `AGENTS.md` / `docs/project/`, в config — journal и краткие ограничения планирования.

### Шаг 3. Подтверждение и запись

1. Показать пользователю:
   - нужен ли был `openspec init`;
   - итоговый **diff** `openspec/config.yaml` (или создание файла);
   - краткое резюме, что попало в `context` и `rules`.
2. **Дождаться явного подтверждения** перед записью файлов и запуском `openspec init`.
3. После записи: `openspec validate` (если есть активные changes); предложить `openspec update` при необходимости.

### Шаг 4. Итог для пользователя

Сообщить:

- OpenSpec готов: путь к `openspec/config.yaml`, journal включён в config.
- Дальше: `openspec new change <имя>`, `/openspec-explore`; journal — до apply; реализация — `/openspec-apply-change` по `tasks.md`.
- Дальше по workflow: [Quickstart](https://openspec.dev/docs/quickstart), skills `/openspec-explore`, `/openspec-propose`, `/openspec-apply-change`, `/openspec-archive-change`.
