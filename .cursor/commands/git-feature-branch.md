# git-feature-branch — Feature-ветка для OpenSpec change

**Назначение:** Создать ветку `{prefix}/<change-id>` от актуальной `develop` (или `main`) **до первого коммита** артефактов этого change и до правок в прикладном коде. **Коммит и staging не выполнять.**

<a id="git-feature-branch"></a>

**Источники:** [git-workflow.md](../../docs/common/git-workflow.md#feature-branch-workflow), разделы README проекта [«Git и workflow»](../../docs/project/README.md#workflow) и [«Структура кода»](../../docs/project/README.md#code-structure)

---

## Когда вызывать

- После артефактов планирования (`openspec/changes/<id>/…`), **перед** `/git-commit` плана и **перед** правками в прикладном коде, если текущая ветка — не `{prefix}/<change-id>`.
- Начало **apply** (`/ops-apply-openspec`), если ветка ещё не та же.
- Пользователь явно просит создать feature-ветку для change.

---

## Алгоритм

1. Определить **change-id** (аргумент команды, активный change из `openspec list`, или уточнить у пользователя).
2. Определить **prefix**: `feat` (по умолчанию), `fix` или `chore` — по смыслу change или запросу.
3. Выполнить `git branch --show-current` и `git status` (только чтение).
4. Если уже на ветке `{prefix}/{change-id}` — сообщить и **завершить** (не создавать дубликат).
5. Иначе показать план:
   - имя ветки: `{prefix}/{change-id}`;
   - команда: скрипт из раздела [«Git и workflow»](../../docs/project/README.md#workflow); если там указано, что скрипт не используется, — команды `git` из следующего пункта;
   - что будет: `fetch` (если есть remote), checkout `develop` (или `main`), pull, `checkout -b`.
6. **Дождаться явного подтверждения** пользователя («да», «создай ветку», …).
7. Только после подтверждения выполнить команды из плана по одной, проверяя результат каждой.
8. Вывести `git branch --show-current` и напомнить: дальше реализация по `tasks.md` ([`/ops-apply-openspec`](ops-apply-openspec.md#ops-apply-openspec)).

## Не делать

- `git add`, `git commit`, изменение файлов OpenSpec без запроса.
- Создавать ветку без подтверждения пользователя.
