# Восстановление и устранение неполадок GSD Pi

## Содержание

- [Содержание](#содержание)
- [Введение](#введение)
- [Первая линия помощи](#первая-линия-помощи)
- [Команда /gsd doctor](#команда-gsd-doctor)
- [Провайдер и ключи](#провайдер-и-ключи)
- [Застрявшая сессия и auto](#застрявшая-сессия-и-auto)
- [Предпочтения не применяются](#предпочтения-не-применяются)
- [Апгрейд и откат версии](#апгрейд-и-откат-версии)
- [Миграция со старого gsd-pi](#миграция-со-старого-gsd-pi)
- [База данных и бэкапы](#база-данных-и-бэкапы)
- [Проект между двумя layout](#проект-между-двумя-layout)
- [Краткая таблица](#краткая-таблица)
- [Дополнительные ресурсы](#дополнительные-ресурсы)

---

## Введение

Рецепты при типичных сбоях GSD Pi. Установка с нуля — [Установка GSD Pi](Установка%20GSD%20Pi.md). Смысл `.gsd/` — [Состояние проекта и каталог .gsd](Состояние%20проекта%20и%20каталог%20.gsd.md).

Полный upstream: [troubleshooting.md](https://github.com/open-gsd/gsd-pi/blob/main/docs/user-docs/troubleshooting.md).

## Первая линия помощи

```text
/gsd status
/gsd doctor
/gsd attention
```

В shell:

```bash
gsd doctor
```

(если доступно в вашей версии как внешняя команда — иначе только внутри TUI).

## Команда /gsd doctor

Проверяет среди прочего:

- структуру и имена в `.gsd/`;
- согласованность roadmap ↔ slice ↔ task;
- состояние завершения в БД и на диске;
- здоровье git worktree (в режимах `worktree` / `branch`);
- блокировки БД и устаревший runtime;
- разбор `PREFERENCES.md` (YAML).

Расширенный ремонт layout: сначала `/gsd doctor rescue` **без** изменений — покажет план и команду с `--consent=…`.

## Провайдер и ключи

**Симптомы:** модель не отвечает, 401, «credentials not found».

**Действия:**

```text
/gsd setup
/gsd keys
/gsd model
```

Проверьте переменные окружения в том же терминале, где запущен `gsd`. Подробно — [Провайдеры моделей GSD Pi](Провайдеры%20моделей%20GSD%20Pi.md).

## Застрявшая сессия и auto

1. `/gsd status` — что выполняется, есть ли пауза или blocker.
2. `/gsd stop` или `/gsd pause`.
3. При субъективном UAT — ответ только в TUI: `/gsd uat-answer …`.
4. После ремонта task recovery — `/gsd recover <action-id>`, затем `/gsd auto`.
5. Глубокий разбор — `/gsd forensics`.

Неинициализированный merge quick — [Автоматизация вне сессии GSD Pi](Автоматизация%20вне%20сессии%20GSD%20Pi.md).

## Предпочтения не применяются

Malformed YAML в `PREFERENCES.md` может приводить к игнорированию всего файла или отдельных ключей. Смотрите вывод `/gsd doctor` (путь, строка, столбец). Исправьте frontmatter — [Конфигурация GSD Pi](Конфигурация%20GSD%20Pi.md).

## Апгрейд и откат версии

Новые major/minor релизы могут поднимать **минимальный Node.js** и **версию схемы** `gsd.db`.

Перед обновлением:

- закройте **все** сессии GSD по проекту, включая worktree;
- скопируйте `.gsd/` целиком (включая `gsd.db`), если возможен откат.

После апгрейда старая версия `gsd-pi` может отказаться открывать БД с новой схемой — обновите пакет или восстановите бэкап.

Откат на предыдущую мажорную версию — пошагово в [Upgrading from 1.23.0 to 1.24.0](https://github.com/open-gsd/gsd-pi/blob/main/docs/user-docs/troubleshooting.md#upgrading-from-1230-to-1240) upstream (принципы применимы и к другим скачкам схемы).

## Миграция со старого gsd-pi

**Симптомы:** конфликт `managed-resources.json`, старый бинарник `gsd-pi` в PATH.

**Действия (PowerShell):**

```powershell
npm uninstall -g gsd-pi
Remove-Item -Force "$env:USERPROFILE\.gsd\.update-check" -ErrorAction SilentlyContinue
Remove-Item -Force "$env:USERPROFILE\.gsd\agent\managed-resources.json" -ErrorAction SilentlyContinue
npm install -g @opengsd/gsd-pi@latest
```

См. также [Установка GSD Pi](Установка%20GSD%20Pi.md).

## База данных и бэкапы

```text
/gsd db restore-backup
/gsd inspect
```

Восстановление **заменяет** БД; GSD требует явный `--consent=…` из preview. Копии `gsd.db.backup-*` создаются при апгрейдах и некоторых операциях adopt.

Не используйте `/gsd migrate` для снятия блокировки БД при активной другой сессии — закройте процессы, использующие `.gsd/`.

## Проект между двумя layout

**Симптомы:** doctor сообщает о застрявшей миграции каталогов (`slice_copy_under_milestone_name`, rescue).

**Действия:**

1. `/gsd doctor rescue` — только preview.
2. Выполнить **точную** команду с напечатанным `--consent=…`.

Headless: `gsd headless doctor rescue` с теми же флагами.

## Краткая таблица

| Симптом                    | Куда смотреть                                                                 |
| -------------------------- | ----------------------------------------------------------------------------- |
| `gsd` не найден            | [Установка GSD Pi](Установка%20GSD%20Pi.md) — PATH                            |
| Нет ответа LLM             | [Провайдеры моделей GSD Pi](Провайдеры%20моделей%20GSD%20Pi.md), `/gsd keys`  |
| Auto остановился           | `/gsd status`, `/gsd attention`, validate-milestone                           |
| Quick не сливается         | [Автоматизация вне сессии GSD Pi](Автоматизация%20вне%20сессии%20GSD%20Pi.md) |
| Битый `.gsd/`              | `/gsd doctor`, `/gsd rebuild markdown`                                        |
| Web не стартует на Windows | [Веб-интерфейс GSD Pi](Веб-интерфейс%20GSD%20Pi.md)                           |

## Дополнительные ресурсы

- [Troubleshooting](https://github.com/open-gsd/gsd-pi/blob/main/docs/user-docs/troubleshooting.md) upstream
- [Команды GSD Pi](Команды%20GSD%20Pi.md)
- [Индекс GSD Pi](GSD%20Pi.md)
