# Настройка OpenSpec Stores

## Содержание

- [Содержание](#содержание)
- [Основные термины](#основные-термины)
- [Необходимое условие](#необходимое-условие)
- [Кто что делает](#кто-что-делает)
- [Создание store](#создание-store)
- [Публикация в git](#публикация-в-git)
- [Подключение машины](#подключение-машины)
- [Подключение кодового репозитория](#подключение-кодового-репозитория)
  - [store-only](#store-only)
  - [store-optional](#store-optional)
  - [Skills в кодовом репозитории](#skills-в-кодовом-репозитории)
- [Перенос локальных specs в store](#перенос-локальных-specs-в-store)
- [Проверка](#проверка)
- [Решение проблем](#решение-проблем)
- [См. также](#см-также)

---

## Основные термины

- **CLI (command-line interface):** программа, которой управляют текстовыми командами в терминале.
- **IDE (integrated development environment):** программа для разработки, например Cursor.
- **`PATH`:** список папок, где система ищет программы.
- **Store:** отдельный git-репозиторий для планов и спек, общий для нескольких проектов.
- **Кодовый репозиторий:** git-репозиторий с кодом приложения.
- **Спека (spec):** описание ожидаемого поведения системы.
- **Change:** папка с планом одного изменения.
- **Checkout, clone:** копия репозитория на вашем диске.
- **Remote:** адрес репозитория на сервере.
- **Commit, push, pull:** сохранить изменения в истории, отправить их на сервер, получить изменения с сервера.
- **Skills:** готовые инструкции для агента.
- **Journal:** файл `journal.md`, дневник обсуждения одного change.

## Необходимое условие

CLI (command-line interface) OpenSpec **уже установлен** и находится в `PATH`:

```powershell
openspec --version
```

Должен напечататься номер версии. Если команды нет — сначала [Установка OpenSpec](../Установка%20OpenSpec.md). Этот файл описывает только store: отдельный репозиторий для планов и его связь с кодовыми проектами.

Нужны также git и доступ к хостингу (например, GitHub), куда будет отправлен store. Обзор режимов: [Stores](Stores.md).

В git должны быть указаны имя и почта: `openspec store setup` делает первый commit и без них завершится ошибкой. Проверка:

```powershell
git config user.name
git config user.email
```

Если какая-то команда ничего не вывела, задайте значения:

```powershell
git config --global user.name "Ваше имя"
git config --global user.email "you@example.com"
```

## Кто что делает

- **Один человек, один раз на команду** создаёт store, публикует его в git.
- **Каждый участник, один раз на машину** клонирует store и регистрирует его в OpenSpec.
- **В каждом кодовом репозитории** один раз прописывают связь со store и при необходимости ставят skills.

Создатель store регистрируется автоматически. Клонированные копии нужно регистрировать отдельно.

## Создание store

Команду можно выполнить из любой папки:

```powershell
openspec store setup
```

CLI спросит:

- имя store, например `shop-plans`;
- каталог (по умолчанию `%USERPROFILE%\openspec\<имя>` на Windows; можно указать свой путь);
- подтверждение создания.

Пример успешного итога:

```text
Store ready: shop-plans
Location: ~\openspec\shop-plans
OpenSpec root: ready
Registry: registered
```

Знак `~` означает вашу домашнюю папку, например `C:\Users\you`.

Дальше к store можно обращаться по имени из любой папки:

```powershell
openspec status --store shop-plans
```

Setup **не** добавляет remote. Это следующий шаг.

## Публикация в git

Сначала создайте пустой репозиторий на хостинге. Затем, подставив его адрес:

```powershell
cd $env:USERPROFILE\openspec\shop-plans
git remote add origin git@github.com:acme/shop-plans.git
git push -u origin HEAD
```

`HEAD` означает текущую ветку, поэтому команда работает и с `main`, и с `master`. При успехе git сообщит, что ветка связана с `origin` (`set up to track`), а на странице репозитория появятся папки `openspec` и `.openspec-store`.

Пока store не отправлен на сервер, другие машины и коллеги его не увидят.

## Подключение машины

Каждый участник (и вы на второй машине):

```powershell
git clone git@github.com:acme/shop-plans.git $env:USERPROFILE\openspec\shop-plans
openspec store register $env:USERPROFILE\openspec\shop-plans
```

Регистрация сообщает OpenSpec, где лежит store. Имя уже записано внутри репозитория в `.openspec-store/store.yaml`. При успехе появится строка `Store registered: shop-plans`.

Проверка из любой папки:

```powershell
openspec status --store shop-plans
```

Ожидается строка вида `Using OpenSpec root: shop-plans (...)`.

Повторная регистрация другого каталога под тем же именем не пройдёт. Сначала:

```powershell
openspec store unregister shop-plans
```

Команда `unregister` только убирает регистрацию, файлы остаются на диске. Не путайте её с `openspec store remove`: та **удаляет папку store** с диска.

## Подключение кодового репозитория

Все команды ниже — из **корня** кодового git-репозитория, не из вложенной папки.

### store-only

Если у репозитория ещё нет своего `openspec/`:

1. Создайте каталог `openspec` и файл `config.yaml` со строкой store. Если `config.yaml` уже есть, вторую команду **не выполняйте**, она заменит его содержимое; добавьте строку в редакторе.

   ```powershell
   cd H:\src\php-api
   New-Item -ItemType Directory -Force openspec
   Set-Content openspec\config.yaml "store: shop-plans"
   ```

2. Не создавайте локальные `specs/` и `changes/`.

Содержимое файла:

```yaml
# php-api/openspec/config.yaml
store: shop-plans
```

После этого команды из корня `php-api` идут в store без `--store`:

```powershell
openspec status
```

Вывод должен начинаться с `Using OpenSpec root: shop-plans`. Если этой строки нет, проверьте `store:` в `config.yaml`: без неё changes будут создаваться в кодовом репозитории.

Файл `config.yaml` коммитят в **кодовый** репозиторий, чтобы у коллег после clone была та же связь. На их машинах store всё равно должен быть зарегистрирован.

Язык артефактов и правила планирования для store-only задают в `openspec/config.yaml` **store**, не флагом `--language` в кодовом репозитории.

### store-optional

Если репозиторий уже ведёт свой `openspec/specs/` и `openspec/changes/`, строку `store:` можно не ставить. Store используют явно:

```powershell
openspec status --store shop-plans
openspec new change add-order-status --store shop-plans
```

Вторая команда — пример: она создаёт в store настоящую папку change.

Пока в проекте есть локальные `specs/` или `changes/`, наличие строки `store:` не переключит запись в store: локальные папки имеют приоритет.

### Skills в кодовом репозитории

Интеграции с Cursor ставят в кодовый репозиторий (или оставляют глобальными на машине). Для store-only `init` не создаёт `specs/` и `changes/` и не переписывает уже существующий `config.yaml`:

```powershell
cd H:\src\php-api
openspec init --scope project --tools cursor
```

При успехе появится `OpenSpec Setup Complete`, а в репозитории — папка `.agents/skills/`.

Без `--scope project` новая установка может положить skills только на машину, и в репозитории их не будет. После init часто нужно перезапустить Cursor или другую IDE (integrated development environment).

То же повторяют в каждом кодовом репозитории, который будет вызывать skills OpenSpec: `vue-web`, `rn-android` и т.д.

Команда `/ops-init` ([ops-init.md](../ops-init.md)) рассчитана на обычный проект: она добавляет правила ведения journal в локальный `config.yaml`. Для store-only порядок другой:

1. Сначала добавьте `store:` в `config.yaml` кодового репозитория и убедитесь, что локальных `specs/` и `changes/` нет.
2. Если journal нужен, добавьте его правила в `openspec/config.yaml` **store**, а не кодового репозитория.

## Перенос локальных specs в store

Если репозиторий раньше работал в режиме repo-local (планы лежали рядом с кодом):

1. Сделайте commit в обоих репозиториях, чтобы можно было вернуться назад.
2. Проверьте, нет ли в store папок с такими же именами, как в `openspec/specs/` и `openspec/changes/` кодового репозитория. Совпавшие объедините вручную: при обычном переносе файлы store могут быть **перезаписаны**.
3. Перенесите содержимое `openspec/specs/` и `openspec/changes/` в те же папки store.
4. Убедитесь, что все файлы на месте, и удалите опустевшие папки в кодовом репозитории. В `openspec/` должен остаться `config.yaml`.
5. Добавьте в этот `config.yaml` строку `store: shop-plans`.
6. Сделайте commit и push в обоих репозиториях: store и кодовом.

Проверка:

```powershell
openspec status
```

Вывод должен начинаться с `Using OpenSpec root: shop-plans`.

## Проверка

```powershell
openspec doctor
openspec context
openspec status --store shop-plans
```

- `doctor` ничего не меняет и печатает найденные проблемы с подсказкой исправления. Если всё в порядке, в разделе `Root` будет `OpenSpec root: ok`.
- `context` показывает, с каким корнем и какими store работает текущий каталог. Вывод начинается с `Working context for ...`.
- `status` выводит строку `Using OpenSpec root: shop-plans (...)`.

Если артефакты оказались не там, где ждали, сначала `doctor`, затем проверьте: нет ли локальных `specs/`/`changes/`, есть ли `store:` в `config.yaml`, зарегистрирован ли store, сделан ли `git pull` в его копии на диске.

## Решение проблем

### `openspec` не найден

CLI не установлен или не в `PATH`. См. [Установка OpenSpec](../Установка%20OpenSpec.md). Откройте новое окно терминала после установки.

### `store setup` сообщает, что не настроены данные git

В сообщении есть `No usable Git commit identity is configured`. Задайте имя и почту, как в разделе [Необходимое условие](#необходимое-условие), и повторите команду.

### Store не находится по имени

Посмотрите, какие store зарегистрированы и где они лежат:

```powershell
openspec store list
```

Возможные причины:

- Машина не регистрировала store: `openspec store register <путь>`.
- Клонировали не туда и зарегистрировали другой каталог.
- Имя в команде не совпадает с `.openspec-store/store.yaml`.

### Команды пишут в кодовый репозиторий, а не в store

Возможные причины:

- В репозитории есть локальные `specs/` или `changes/`. Для store-only их нужно убрать после переноса.
- В `openspec/config.yaml` нет строки `store:`.

Чтобы выбрать store для одной команды, явно передайте `--store shop-plans`.

### Коллега не видит change

Change сначала существует только в вашей копии store. Нужны commit и push **репозитория store**, затем `git pull` у коллеги. Push кодового репозитория спеки не обновляет.

### `openspec init` выдаёт ошибку про подкаталог или `--language`

Init для интеграций запускают из корня кодового репозитория. `--language` в режиме store-only запрещён: язык задают в `config.yaml` store.

## См. также

- [Stores](Stores.md) — режимы и ограничения
- [Процесс работы со Stores](Процесс%20работы%20со%20Stores.md) — рабочий цикл и пример на трёх проектах
- [Установка OpenSpec](../Установка%20OpenSpec.md)
- [Stores (beta)](https://openspec.dev/docs/stores)
