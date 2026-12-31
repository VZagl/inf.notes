# Провайдеры моделей GSD Pi

## Содержание

- [Содержание](#содержание)
- [Введение](#введение)
- [Краткая таблица](#краткая-таблица)
- [Настройка через мастер](#настройка-через-мастер)
- [Anthropic (Claude)](#anthropic-claude)
- [Cursor Agent](#cursor-agent)
- [OpenAI, Gemini, OpenRouter и др.](#openai-gemini-openrouter-и-др)
- [Локальные модели](#локальные-модели)
- [Проверка настройки](#проверка-настройки)
- [Типичные ошибки](#типичные-ошибки)
- [Дополнительные ресурсы](#дополнительные-ресурсы)

---

## Введение

Документ про **подключение провайдеров LLM** к GSD Pi. Установка `gsd` — [Установка GSD Pi](Установка%20GSD%20Pi.md). Файлы `PREFERENCES.md` и маршрутизация моделей — [Конфигурация GSD Pi](Конфигурация%20GSD%20Pi.md).

Полный upstream-гайд: [providers.md](https://github.com/open-gsd/gsd-pi/blob/main/docs/user-docs/providers.md).

## Краткая таблица

| Провайдер        | Аутентификация            | Переменная / требование                       |
| ---------------- | ------------------------- | --------------------------------------------- |
| Anthropic        | API key (ключ API)        | `ANTHROPIC_API_KEY`                           |
| Cursor Agent     | Локальный CLI или API key | `cursor-agent` + опционально `CURSOR_API_KEY` |
| OpenAI           | API key                   | `OPENAI_API_KEY`                              |
| Google Gemini    | API key                   | `GEMINI_API_KEY`                              |
| OpenRouter       | API key                   | `OPENROUTER_API_KEY`                          |
| Groq             | API key                   | `GROQ_API_KEY`                                |
| GitHub Copilot   | OAuth                     | `GH_TOKEN`                                    |
| Ollama           | Локально, без ключа       | автодискавери                                 |
| LM Studio / vLLM | Локально                  | часто нужен `models.json`                     |

## Настройка через мастер

```text
/gsd setup
```

или при первом `gsd` после установки. Внутри сессии смена модели: `/gsd model` или `/model`.

Ключи **инструментов** (поиск, Context7) — не путать с провайдером LLM: `/gsd keys` ([Конфигурация GSD Pi](Конфигурация%20GSD%20Pi.md)).

## Anthropic (Claude)

Рекомендуемый вариант для глубокой интеграции (поиск, extended thinking, кэш промптов).

**API key:**

```powershell
$env:ANTHROPIC_API_KEY = "sk-ant-…"
```

Или вставить ключ в `/gsd setup`. Ключ: [console.anthropic.com](https://console.anthropic.com/settings/keys).

**Подписка Claude Code:** установите официальный CLI Claude Code, войдите через `/login` в Claude Code; GSD может маршрутизировать через него без передачи пароля подписки в GSD. Подробно — [claude-code-subscription.md](https://github.com/open-gsd/gsd-pi/blob/main/docs/user-docs/claude-code-subscription.md) upstream.

OAuth в браузере для Anthropic в GSD **не поддерживается**.

## Cursor Agent

Актуально для работы в экосистеме Cursor:

1. Установите и аутентифицируйте локальный CLI **`cursor-agent`** (как описано в документации Cursor).
2. В GSD выберите провайдер **cursor-agent** в `/gsd setup`.
3. При использовании API вместо CLI задайте `CURSOR_API_KEY` в окружении.

GSD Pi при этом остаётся терминальным control plane; это не замена [GSD Core](../gsd-core/GSD%20Core.md) в IDE, а отдельный оркестратор с маршрутизацией на Cursor Agent.

Сочетание Core (slash-команды в чате) и Pi (терминал) возможно; согласуйте, где хранится план — `.planning/` vs `.gsd/` ([GSD (Get Shit Done)](<../GSD%20(Get%20Shit%20Done).md>)).

## OpenAI, Gemini, OpenRouter и др.

Для встроенных провайдеров достаточно соответствующей переменной окружения или ввода ключа в мастере. OpenRouter и кастомные endpoint могут требовать записей в `models.json` ([Конфигурация GSD Pi](Конфигурация%20GSD%20Pi.md)).

Облачные провайдеры (Bedrock, Azure OpenAI, Vertex) — **IAM (identity and access management)** или ключи по таблице в [providers.md](https://github.com/open-gsd/gsd-pi/blob/main/docs/user-docs/providers.md).

## Локальные модели

**Ollama** — обычно без настройки, GSD находит локальный сервер.

**LM Studio, vLLM, SGLang** — укажите модели в `models.json` (глобально или в проекте). Убедитесь, что endpoint доступен с машины, где запущен `gsd`.

## Проверка настройки

В сессии:

```text
/gsd model
/gsd show-config
```

При ошибках аутентификации:

```text
/gsd keys
/gsd doctor
```

## Типичные ошибки

- **Провайдер не найден** — CLI не в `PATH` (для cursor-agent / claude) или неверное имя в prefs.
- **401 / invalid key** — переменная окружения пуста; в shell ключ перекрывает сохранённый в `auth.json`.
- **Нет веб-поиска** — для не-Anthropic моделей добавьте Brave/Tavily через `/gsd keys`.

## Дополнительные ресурсы

- [Provider Setup](https://github.com/open-gsd/gsd-pi/blob/main/docs/user-docs/providers.md) upstream
- [Быстрый старт GSD Pi](Быстрый%20старт%20GSD%20Pi.md)
- [Восстановление и устранение неполадок GSD Pi](Восстановление%20и%20устранение%20неполадок%20GSD%20Pi.md)
