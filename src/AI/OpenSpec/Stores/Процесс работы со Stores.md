# Процесс работы с OpenSpec Stores

## Содержание

- [Содержание](#содержание)
- [Основные термины](#основные-термины)
- [Необходимое условие](#необходимое-условие)
- [Что не меняется](#что-не-меняется)
- [Перед каждой сессией](#перед-каждой-сессией)
- [Куда попадает change](#куда-попадает-change)
- [Propose, review, apply, archive](#propose-review-apply-archive)
- [Два репозитория и коммиты](#два-репозитория-и-коммиты)
  - [Два вопроса про репозиторий](#два-вопроса-про-репозиторий)
- [Пример: PHP, Vue и React Native](#пример-php-vue-и-react-native)
  - [Схема](#схема)
  - [Одноразовая настройка](#одноразовая-настройка)
  - [Фича add-order-status](#фича-add-order-status)
  - [Куда коммитить](#куда-коммитить)
- [Параллельная работа](#параллельная-работа)
- [Рекомендации](#рекомендации)
- [См. также](#см-также)

---

## Основные термины

- **CLI (command-line interface):** программа, которой управляют текстовыми командами в терминале.
- **API (application programming interface):** правила, по которым программы обмениваются данными.
- **PR (pull request):** запрос на проверку и включение изменений в общий репозиторий.
- **UI (user interface):** то, что пользователь видит на экране и с чем взаимодействует.
- **PHP (PHP: Hypertext Preprocessor):** язык программирования, на котором в примере написана серверная часть.
- **Store:** отдельный git-репозиторий для планов и спек, общий для нескольких проектов.
- **Кодовый репозиторий:** git-репозиторий с кодом приложения.
- **Спека (spec):** описание ожидаемого поведения системы.
- **Delta-спека:** описание только того, что меняется в требованиях.
- **Change:** папка с планом одного изменения.
- **Фича:** новая возможность продукта.
- **Propose, review, apply, archive:** составить план, проверить его, реализовать, завершить change и обновить спеки.
- **Scope:** границы работы, то есть что входит в задачу.
- **Backend:** серверная часть приложения.
- **Checkout, clone:** копия репозитория на вашем диске.
- **Worktree:** дополнительная рабочая папка того же репозитория, обычно для другой ветки.
- **Commit, push, pull:** сохранить изменения в истории, отправить их на сервер, получить изменения с сервера.
- **Skills:** готовые инструкции для агента.

## Необходимое условие

- CLI (command-line interface) OpenSpec уже установлен глобально или доступен в каждом кодовом проекте. Установка: [Установка OpenSpec](../Установка%20OpenSpec.md).
- Store создан, отправлен на сервер и зарегистрирован на машине; кодовые репозитории подключены. Порядок: [Настройка Stores](Настройка%20Stores.md).
- Базовый смысл шагов explore → archive тот же, что в [Процесс работы с OpenSpec](../Процесс%20работы%20с%20OpenSpec.md). Ниже — отличия из-за двух git-репозиториев.

## Что не меняется

Для человека и агента порядок работы тот же: обдумать, предложить план, проверить план, реализовать по `tasks.md`, заархивировать. Skills в Cursor вызываются так же: `/openspec-propose`, `/openspec-apply-change`, `/openspec-archive-change`.

Меняется **место** артефактов (файлов планирования). Там, где обычный мануал пишет `openspec/changes/...`, в режиме store-only это путь внутри store, а не рядом с кодом.

## Перед каждой сессией

CLI store не обновляет. Перед планированием или apply:

```powershell
cd $env:USERPROFILE\openspec\shop-plans
git pull
```

Git сообщит, что получил изменения, или ответит `Already up to date.`

Без pull агент читает старые specs и changes с диска. Отдельно обновите кодовый репозиторий, в котором будете работать: `git pull` в `php-api` не обновляет store, и наоборот.

Чтобы агент в одном окне видел и код, и store, можно открыть workset — сохранённый список папок (см. [Stores](Stores.md#worksets)). Иначе он видит только ту папку, из которой запущен.

## Куда попадает change

В репозитории **store-only** со строкой `store: shop-plans` создание change из корня проекта пишет в store:

```powershell
cd H:\src\vue-web
openspec new change add-order-status
```

```text
Using OpenSpec root: shop-plans (...)
Created change 'add-order-status' at ...\openspec\shop-plans\openspec\changes\add-order-status\
```

В репозитории **store-optional** без `--store` change останется в локальном `openspec/` проекта. Для общей фичи явно укажите store в команде или в запросе агенту.

Журнал `journal.md` (дневник обсуждения), если вы его ведёте до apply, тоже лежит в папке change **внутри store**. На apply опора по-прежнему на `tasks.md`, не на journal.

## Propose, review, apply, archive

1. **Propose** — **файлы → store.** Cursor может быть открыт в любом кодовом репозитории или в папке store; артефакты всё равно появляются в store: `proposal.md`, delta-`specs/`, при необходимости `design.md`, `tasks.md` в `shop-plans/openspec/changes/<имя>/`.
2. **Review** — **файлы → store.** Правки тех же путей в store. **Commit / push:** только store, пока план не на сервере — коллеги и другие ваши копии его не видят.
3. **Apply** — **код → открытый кодовый репозиторий; прогресс → store.** Запускайте в том репозитории, чей код меняете (`php-api`, `vue-web` и т.д.). Агент читает change из store и правит только этот репозиторий. Отметки в `tasks.md` пишутся в store.
4. **Archive** — **файлы → store.** Когда реализация согласована во всех нужных кодовых репозиториях: delta-спеки вливаются в `shop-plans/openspec/specs/`, папка change уходит в `changes/archive/`. Slash-команду можно вызвать из любой подключённой папки, но **commit / push после archive — только в store**, не в кодовых репозиториях.

Если фича касается только backend, apply в Vue и React Native не нужен. Archive логично делать, когда закрыт scope, зафиксированный в `proposal.md` и `tasks.md`. Удобно разнести задачи по репозиториям прямо в `tasks.md` (блоки «php-api», «vue-web», «rn-android»).

Продолжить прерванный apply можно в новом чате того же кодового репозитория: прогресс сохранён в отметках `tasks.md` store. Сначала `git pull` в store.

## Два репозитория и коммиты

Это два независимых git-репозитория. OpenSpec не делает в них commit и не связывает их.

| Что изменилось                                                    | Какой репозиторий                   |
| ----------------------------------------------------------------- | ----------------------------------- |
| `proposal.md`, delta-спеки, `design.md`, `tasks.md`, `journal.md` | store                               |
| Код PHP, Vue или React Native                                     | соответствующий кодовый репозиторий |
| После archive: обновлённые `openspec/specs/` и папка в `archive/` | store                               |
| Строка `store:` и skills проекта                                  | кодовый репозиторий                 |

Типичный порядок PR (pull request): сначала (или вместе) PR в store с планом, затем PR в затронутые кодовые репозитории со ссылкой на имя change. CLI это не автоматизирует.

Не пытайтесь объединить код и store в одном коммите: это разные репозитории с разными адресами на сервере.

### Два вопроса про репозиторий

На каждом шаге ниже отвечайте отдельно на два вопроса (они не всегда совпадают):

1. **Где открыт проект в Cursor** — из какой папки удобно вызывать агента slash-командой. Это может быть `php-api`, `vue-web` или папка store на диске.
2. **Куда делать `git commit` и `git push`** — в какой **git-репозиторий** попадает история изменений. Для планов и archive почти всегда это store (в примере — `shop-plans`); для кода — соответствующий кодовый репозиторий.

Файлы планирования OpenSpec пишет в **копию store на диске** (после `openspec store register`), даже если Cursor открыт в кодовом проекте. Commit в git при этом вы делаете вручную и только в том репозитории, куда относится изменение.

## Пример: PHP, Vue и React Native

Вымышленный продукт из трёх кодовых проектов, которые обязаны держать один API (application programming interface) и одинаковые правила UI (user interface) и логики:

- `shop-plans` — store;
- `php-api` — backend на PHP (PHP: Hypertext Preprocessor);
- `vue-web` — веб-клиент на Vue;
- `rn-android` — нативное приложение на React Native.

Спека в store описывает **поведение** (контракт API, экраны, ошибки), а не классы PHP или компоненты Vue. Контракт API — это договорённость о том, какие данные сервер принимает и возвращает.

### Схема

Все три кодовых репозитория в режиме store-only:

```text
shop-plans/openspec/specs/          единый контракт
shop-plans/openspec/changes/        общий план фичи
        ▲
        │ store: shop-plans
php-api     vue-web     rn-android
```

### Одноразовая настройка

CLI уже стоит, пустой репозиторий на хостинге создан. Создатель store:

```powershell
openspec store setup
# имя: shop-plans
cd $env:USERPROFILE\openspec\shop-plans
git remote add origin git@github.com:acme/shop-plans.git
git push -u origin HEAD
```

В каждом кодовом репозитории:

```yaml
# php-api, vue-web и rn-android: openspec/config.yaml
store: shop-plans
```

```powershell
cd H:\src\php-api
openspec init --scope project --tools cursor
```

То же для `vue-web` и `rn-android`. Коллеги клонируют store и выполняют `openspec store register`. Подробности: [Настройка Stores](Настройка%20Stores.md).

### Фича add-order-status

Нужно показать статус заказа в вебе и в приложении; backend отдаёт поле в API. Один change на три кодовых репозитория; план и спеки живут в store `shop-plans`.

### Куда коммитить

«Да» в колонке store — сделать `git commit` и `git push` в **репозитории store** `shop-plans` (в папке `$env:USERPROFILE\openspec\shop-plans` или в вашем пути к клону). «Да» в колонке кодового репозитория — commit и push **только в этот проект**. Slash-команды не заменяют git: после них при необходимости коммитьте вручную в нужный репозиторий.

| Шаг                                  | Store `shop-plans`   | `php-api` | `vue-web` | `rn-android` |
| ------------------------------------ | -------------------- | --------- | --------- | ------------ |
| Propose и review                     | да                   | нет       | нет       | нет          |
| Apply backend                        | отметки в `tasks.md` | код       | нет       | нет          |
| Apply веб                            | отметки в `tasks.md` | нет       | код       | нет          |
| Apply Android                        | отметки в `tasks.md` | нет       | нет       | код          |
| Archive (команда и commit после неё) | да                   | нет       | нет       | нет          |

```mermaid
flowchart LR
  pullStore["git pull shop-plans"]
  propose["Propose в store"]
  commitPlan["commit и push store"]
  applyApi["Apply в php-api"]
  applyWeb["Apply в vue-web"]
  applyRn["Apply в rn-android"]
  archive["Archive обновляет specs в store"]
  pullStore --> propose --> commitPlan --> applyApi
  commitPlan --> applyWeb
  commitPlan --> applyRn
  applyApi --> archive
  applyWeb --> archive
  applyRn --> archive
```

1. Подтяните store с сервера.  
   **Открыта папка:** любая (команда задаёт каталог).  
   **Меняются файлы:** нет, только обновление копии store.  
   **Commit / push:** не нужен.

   ```powershell
   cd $env:USERPROFILE\openspec\shop-plans
   git pull
   ```

2. Propose.  
   **Открыта папка:** любой из `php-api`, `vue-web`, `rn-android` или `$env:USERPROFILE\openspec\shop-plans` — главное, чтобы store `shop-plans` был зарегистрирован на машине.  
   **Меняются файлы:** только store — `openspec/changes/add-order-status/`.  
   **Commit / push:** пока не нужен (сначала review).

   ```text
   /openspec-propose add-order-status
   ```

   В `proposal.md` и delta-спеках — контракт API и поведение обоих клиентов; в `tasks.md` — блоки задач для `php-api`, `vue-web` и `rn-android`.

3. Review и публикация плана.  
   **Открыта папка:** как на шаге 2 (редактируете файлы в store на диске).  
   **Меняются файлы:** только store.  
   **Commit / push:** **только** репозиторий store `shop-plans`.

4. Apply по репозиториям.  
   **Открыта папка:** по очереди `php-api`, `vue-web`, `rn-android` (каждый apply — лучше в новом чате).  
   **Меняются файлы:** код в открытом кодовом репозитории; отметки в `tasks.md` — в store.  
   **Commit / push:** код — в **тот** кодовый репозиторий, который открыт; отметки в `tasks.md` — снова **только** store `shop-plans`.

   ```text
   # открыт php-api
   Примени change add-order-status. Делай только задачи блока php-api.
   ```

   ```text
   # открыт vue-web
   Примени change add-order-status. Делай только задачи блока vue-web.
   ```

   ```text
   # открыт rn-android
   Примени change add-order-status. Делай только задачи блока rn-android.
   ```

5. Archive и финальная синхронизация store.  
   **Открыта папка:** любой из подключённых кодовых репозиториев или `$env:USERPROFILE\openspec\shop-plans`.  
   **Меняются файлы:** только store — обновляются `openspec/specs/`, папка change переходит в `openspec/changes/archive/`. Код в `php-api`, `vue-web` и `rn-android` **не** меняется.  
   **Commit / push:** сразу после archive — **только** store `shop-plans`. В кодовых репозиториях на этом шаге commit не нужен. Затем каждый участник выполняет `git pull` в своей копии store.

   Когда все три блока в `tasks.md` закрыты:

   ```text
   /openspec-archive-change add-order-status
   ```

   Затем в терминале:

   ```powershell
   cd $env:USERPROFILE\openspec\shop-plans
   git add -A
   git commit -m "archive: add-order-status"
   git push
   ```

## Параллельная работа

По умолчанию на машине одна копия store. Два worktree одного кодового репозитория будут править один и тот же каталог store. Для параллельных фич в `config.yaml` кодового репозитория задают `checkout: dedicated` (отдельная копия store) — см. [Stores](Stores.md#worktrees-и-dedicated-checkout).

Разные люди на разных машинах работают в своих копиях store и синхронизируются через git, как с обычным репозиторием.

## Рекомендации

- Одна фича, которая затрагивает несколько репозиториев, — один change в store, а не три независимых плана.
- Спеки пишите про наблюдаемое поведение и контракт, не про детали реализации.
- Перед propose и apply выполняйте `git pull` в store.
- Не архивируйте, пока не закрыт согласованный scope по всем затронутым клиентам и API.
- Если в строке `Using OpenSpec root` указано не то место, сначала выполните `openspec doctor`.
- Stores в beta: после обновления CLI сверьте команды с [официальной страницей](https://openspec.dev/docs/stores).

## См. также

- [Stores](Stores.md)
- [Настройка Stores](Настройка%20Stores.md)
- [Процесс работы с OpenSpec](../Процесс%20работы%20с%20OpenSpec.md)
- [Stores (beta)](https://openspec.dev/docs/stores)
- [Worksets (beta)](https://openspec.dev/docs/worksets)
