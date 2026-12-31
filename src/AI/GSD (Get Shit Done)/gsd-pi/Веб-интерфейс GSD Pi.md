# Веб-интерфейс GSD Pi

## Содержание

- [Содержание](#содержание)
- [Введение](#введение)
- [Быстрый запуск](#быстрый-запуск)
- [Флаги CLI](#флаги-cli)
- [Аутентификация и LAN](#аутентификация-и-lan)
- [Возможности UI](#возможности-ui)
- [Ограничение Windows](#ограничение-windows)
- [Node.js 24](#nodejs-24)
- [Дополнительные ресурсы](#дополнительные-ресурсы)

---

## Введение

Документ про **браузерный** control plane GSD Pi (`gsd --web`). Терминальный TUI и команды `/gsd` — [Команды GSD Pi](Команды%20GSD%20Pi.md). Установка — [Установка GSD Pi](Установка%20GSD%20Pi.md).

Upstream: [web-interface.md](https://github.com/open-gsd/gsd-pi/blob/main/docs/user-docs/web-interface.md).

## Быстрый запуск

```bash
gsd --web
```

Запускается локальный веб-сервер и открывается dashboard в браузере по умолчанию. По умолчанию привязка: `127.0.0.1:3000`.

## Флаги CLI

```bash
gsd --web --host 127.0.0.1 --port 8080 --allowed-origins "https://example.com"
```

| Флаг                | По умолчанию | Назначение                                  |
| ------------------- | ------------ | ------------------------------------------- |
| `--host`            | `127.0.0.1`  | Адрес привязки                              |
| `--port`            | `3000`       | Порт                                        |
| `--allowed-origins` | (нет)        | Список CORS origin через запятую            |
| `--no-auth`         | выкл.        | Отключить встроенную проверку bearer-токена |

## Аутентификация и LAN

`--no-auth` снимает встроенную защиту токеном. На **не loopback** хосте (например `0.0.0.0`) GSD **откажется** стартовать без явного признания риска.

Безопасный вариант только для localhost:

```bash
gsd --web --no-auth
```

Для доступа из локальной сети без токена нужны **оба** условия: не-loopback bind и переменная согласия.

PowerShell:

```powershell
$env:GSD_WEB_ALLOW_UNAUTHENTICATED_LAN = "1"
gsd --web --host 0.0.0.0 --no-auth
```

Это открывает API терминала и файлов для любого клиента в сети, если нет внешнего firewall или reverse proxy с аутентификацией. Используйте только за VPN, прокси или в доверенной границе сети.

Токен веб-UI сохраняется в `sessionStorage` браузера между обновлениями страницы.

## Возможности UI

- dashboard milestones, slices и tasks;
- обновления прогресса в реальном времени (SSE — server-sent events, события с сервера);
- несколько проектов через параметр URL `?project=`;
- смена корня проекта без перезапуска сервера;
- onboarding ключей и провайдеров в браузере;
- выбор модели и провайдера.

Архитектурно UI общается с локальным bridge и дочерним процессом `gsd --mode rpc` на проект.

## Ограничение Windows

На **Windows** веб-сборка может быть **пропущена** из-за проблем Next.js/webpack с системными каталогами (EPERM). **CLI и TUI остаются полностью рабочими**; для control plane используйте терминал или машину macOS/Linux, если нужен именно web UI.

## Node.js 24

На Node 24 ранние версии GSD могли падать с `ERR_UNSUPPORTED_NODE_MODULES_TYPE_STRIPPING` при старте web. Обновите `@opengsd/gsd-pi` до актуального release ([Установка GSD Pi](Установка%20GSD%20Pi.md)).

Переменные окружения веб-сервера — в [configuration.md](https://github.com/open-gsd/gsd-pi/blob/main/docs/user-docs/configuration.md) upstream.

## Дополнительные ресурсы

- [Web Interface](https://github.com/open-gsd/gsd-pi/blob/main/docs/user-docs/web-interface.md) upstream
- [Конфигурация GSD Pi](Конфигурация%20GSD%20Pi.md)
- [Индекс GSD Pi](GSD%20Pi.md)
