# Установка GSD Pi

## Содержание

- [Содержание](#содержание)
- [Введение](#введение)
- [Что нужно заранее](#что-нужно-заранее)
- [Рекомендуемая установка](#рекомендуемая-установка)
- [Глобальная установка через npm](#глобальная-установка-через-npm)
- [pnpm](#pnpm)
- [Проверка установки](#проверка-установки)
- [PATH и «gsd не найден»](#path-и-gsd-не-найден)
- [Обновление](#обновление)
- [Миграция со старого пакета gsd-pi](#миграция-со-старого-пакета-gsd-pi)
- [Удаление](#удаление)
- [Дополнительные ресурсы](#дополнительные-ресурсы)

---

## Введение

Документ описывает **установку и обновление** CLI `gsd` на вашей машине. Первый запуск в репозитории, провайдеры и workflow — в [Быстрый старт GSD Pi](Быстрый%20старт%20GSD%20Pi.md) и [Провайдеры моделей GSD Pi](Провайдеры%20моделей%20GSD%20Pi.md).

Официальный раздел upstream: [Getting Started — Install](https://github.com/open-gsd/gsd-pi/blob/main/docs/user-docs/getting-started.md#install-gsd-pi).

## Что нужно заранее

| Компонент                        | Минимум                       | Рекомендуется                                       |
| -------------------------------- | ----------------------------- | --------------------------------------------------- |
| Node.js                          | 22.19.0                       | 24 **LTS (long-term support)** — долгосрочная ветка |
| npm (Node Package Manager)       | идёт с Node.js                | последняя LTS-сборка Node.js                        |
| Git                              | 2.20                          | актуальная стабильная                               |
| Учётные данные провайдера модели | один поддерживаемый провайдер | тот, что уже использует команда                     |

Проверка версий:

```powershell
node --version
npm --version
git --version
```

```bash
node --version
npm --version
git --version
```

Особые случаи платформы — в [README](https://github.com/open-gsd/gsd-pi/blob/main/README.md) upstream.

## Рекомендуемая установка

Интерактивный установщик (глобально и с подсказками по провайдеру):

```bash
npx @opengsd/gsd-pi@latest
```

Для CI и скриптов без вопросов:

```bash
npx @opengsd/gsd-pi@latest --yes
```

## Глобальная установка через npm

```bash
npm install -g @opengsd/gsd-pi@latest
```

Повторный запуск `npx @opengsd/gsd-pi@latest` подходит для переустановки или обновления через тот же механизм.

## pnpm

Опционально: на любой ОС можно использовать **npm / npx** из разделов выше. Ниже — типичная установка через pnpm на Linux (bash):

```bash
pnpm setup
exec $SHELL -l
pnpm add -g @opengsd/gsd-pi@latest
```

Если pnpm сообщает, что каталог глобальных бинарников не в `PATH`, выполните `pnpm setup`, откройте **новый** терминал и повторите установку.

## Проверка установки

```bash
gsd --version
```

Ожидаемый результат: в консоли печатается **номер версии** пакета (без сообщения вроде «command not found» / «команда не найдена»). Команда `gsd` без флагов открывает **TUI (text user interface)** — полноэкранный интерфейс в терминале — или мастер первичной настройки.

## PATH и «gsd не найден»

Если команда `gsd` не находится:

```bash
npm prefix -g
```

Добавьте каталог `bin` внутри выведенного пути в переменную `PATH` пользователя, затем откройте новый терминал. Установщик при setup обычно предупреждает, если `PATH` настроен неверно.

## Обновление

После первой установки из shell (вне сессии GSD):

```bash
gsd upgrade
```

`gsd update` — то же самое. Внутри сессии GSD: `/gsd update` или `/gsd upgrade`.

При несовпадении версии пакета и синхронизированных ресурсов см. [Восстановление и устранение неполадок GSD Pi](Восстановление%20и%20устранение%20неполадок%20GSD%20Pi.md).

## Миграция со старого пакета gsd-pi

Раньше распространялся глобальный npm-пакет **`gsd-pi`** без области имён. Сейчас используйте только **`@opengsd/gsd-pi`**.

Linux (bash):

```bash
npm uninstall -g gsd-pi
rm -f ~/.gsd/.update-check ~/.gsd/agent/managed-resources.json
npm install -g @opengsd/gsd-pi@latest
```

Windows (PowerShell):

```powershell
npm uninstall -g gsd-pi
Remove-Item -Force "$env:USERPROFILE\.gsd\.update-check" -ErrorAction SilentlyContinue
Remove-Item -Force "$env:USERPROFILE\.gsd\agent\managed-resources.json" -ErrorAction SilentlyContinue
npm install -g @opengsd/gsd-pi@latest
```

Если старый пакет ставился с правами администратора, для `npm uninstall` на Windows может понадобиться терминал **от имени администратора**.

Подробности и edge cases — [Upgrade from older gsd-pi installs](https://github.com/open-gsd/gsd-pi/blob/main/docs/user-docs/troubleshooting.md#upgrade-from-older-gsd-pi-installs) upstream.

## Удаление

```bash
npm uninstall -g @opengsd/gsd-pi
```

Глобальные настройки остаются в `~/.gsd/` (или в каталоге из `GSD_HOME`, если задан). Удалите каталог вручную, если нужна полная очистка. Состояние **проектов** в `.gsd/` в репозиториях не трогается.

## Дополнительные ресурсы

- [Быстрый старт GSD Pi](Быстрый%20старт%20GSD%20Pi.md)
- [Конфигурация GSD Pi](Конфигурация%20GSD%20Pi.md) — после установки
- [README GSD Pi](https://github.com/open-gsd/gsd-pi/blob/main/README.md)
