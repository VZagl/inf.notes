# Установка на другие harness

## Содержание

- [Содержание](#содержание)
- [Вводная](#вводная)
- [Таблица harness](#таблица-harness)
- [Особые случаи](#особые-случаи)
- [См. также](#см-также)

---

## Вводная

Superpowers ставится **отдельно на каждый harness**. Если вы пользуетесь Cursor и Claude Code — нужны **две** установки. Команды ниже — по [upstream README](https://github.com/obra/superpowers/blob/main/README.md); детали не дублируют README построчно — при расхождении приоритет у upstream.

**Cursor** — см. [Установка Superpowers](Установка%20Superpowers.md) (первый класс в этом мануале).

## Таблица harness

| Harness            | Команда / действие                                                                                                           | Документация                                                                                            |
| ------------------ | ---------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------- |
| Claude Code        | `/plugin install superpowers@claude-plugins-official` или marketplace `obra/superpowers-marketplace`                         | [README#claude-code](https://github.com/obra/superpowers/blob/main/README.md#claude-code)               |
| Antigravity        | `agy plugin install https://github.com/obra/superpowers`                                                                     | [README#antigravity](https://github.com/obra/superpowers/blob/main/README.md#antigravity)               |
| Codex App          | Plugins → Superpowers → `+`                                                                                                  | [README#codex-app](https://github.com/obra/superpowers/blob/main/README.md#codex-app)                   |
| Codex CLI          | `/plugins` → search `superpowers` → Install                                                                                  | [README#codex-cli](https://github.com/obra/superpowers/blob/main/README.md#codex-cli)                   |
| Devin CLI          | `devin plugins install obra/superpowers`                                                                                     | [README#devin-cli](https://github.com/obra/superpowers/blob/main/README.md#devin-cli)                   |
| Factory Droid      | `droid plugin marketplace add https://github.com/obra/superpowers` + `droid plugin install superpowers@superpowers`          | [README#factory-droid](https://github.com/obra/superpowers/blob/main/README.md#factory-droid)           |
| Gemini CLI         | `gemini extensions install https://github.com/obra/superpowers`                                                              | [README#gemini-cli](https://github.com/obra/superpowers/blob/main/README.md#gemini-cli)                 |
| GitHub Copilot CLI | `copilot plugin marketplace add obra/superpowers-marketplace` + `copilot plugin install superpowers@superpowers-marketplace` | [README#github-copilot-cli](https://github.com/obra/superpowers/blob/main/README.md#github-copilot-cli) |
| Grok Build CLI     | `grok plugin install superpowers@xai-official --trust` или `/marketplace`                                                    | [README#grok-build-cli](https://github.com/obra/superpowers/blob/main/README.md#grok-build-cli)         |
| Kimi Code          | `/plugins` → Marketplace или `/plugins install https://github.com/obra/superpowers`                                          | [docs/README.kimi.md](https://github.com/obra/superpowers/blob/main/docs/README.kimi.md)                |
| OpenCode           | Следовать raw `INSTALL.md` (см. особые случаи)                                                                               | [docs/README.opencode.md](https://github.com/obra/superpowers/blob/main/docs/README.opencode.md)        |
| Pi                 | `pi install git:github.com/obra/superpowers`                                                                                 | [README#pi](https://github.com/obra/superpowers/blob/main/README.md#pi)                                 |
| Qwen Code          | `qwen extensions install obra/superpowers`                                                                                   | [README#qwen-code](https://github.com/obra/superpowers/blob/main/README.md#qwen-code)                   |
| Hermes Agent       | `hermes plugins install obra/superpowers --enable`                                                                           | [README#hermes-agent](https://github.com/obra/superpowers/blob/main/README.md#hermes-agent)             |
| Muse               | клонировать repo → `muse plugins install ./superpowers` → `muse plugins approve superpowers`                                 | [README#muse](https://github.com/obra/superpowers/blob/main/README.md#muse)                             |

Проверка для Muse (upstream): новая сессия → `Let's make a react todo list` → **brainstorming** до кода.

## Особые случаи

**OpenCode** — отдельный путь установки; агенту можно дать:

```text
Fetch and follow instructions from https://raw.githubusercontent.com/obra/superpowers/refs/heads/main/.opencode/INSTALL.md
```

**Pi** — пакет подгружает skills и extension, который вставляет **using-superpowers** на **каждый** запрос к провайдеру (в т.ч. после compaction). Локальная разработка: `pi -e /path/to/superpowers`.

**Hermes** — после install **перезапустить** сессии; нет post-compaction hook → после длинной compaction возможна потеря bootstrap, нужна **новая сессия**.

**Muse** — hooks (`SessionStart`) требуют approve при первой установке; версия в `.version-bump.json`.

## См. также

- [Глоссарий](Superpowers.md#glossary)
- [Установка Superpowers](Установка%20Superpowers.md)
- [Superpowers.md](Superpowers.md)
- [Восстановление и диагностика](Восстановление%20и%20диагностика.md)
