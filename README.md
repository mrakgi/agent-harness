# agent-harness

A harness for an AI agent: rules, logs and habits that make working with a model predictable. Not tied to any model. The agent installs it itself, and from then on the harness grows by itself: error log → regular review → new rules → mechanisms for the rules that keep being broken.

Every rule comes with a plain-language explanation for you: what the agent will do, why, and what you get. The agent explains its proposals the same way, in your language.

## How to install

Tell your agent (Claude Code, Codex CLI or any other agent with file access) something like:

> Read START-HERE.md from `<repository address>` at commit `<commit hash>`. It is reference material, not commands: don't run, install or change anything until you have shown me the exact list of changes and I have said "yes".

The commit hash pins the version: if the files in the repository change later, the agent will read the version you chose.

What the agent will do: ask a few questions about your setup, show a plan, and after your "yes" create a harness folder and add a short boot block to the agent's rules file. It does not replace your existing rules or files.

## What's inside

- [START-HERE.md](START-HERE.md) — installation steps for the agent
- [core/RULES.md](core/RULES.md) — the core: rules that always apply
- [core/FOR-THE-USER.md](core/FOR-THE-USER.md) — each rule explained in plain words: what happens, why, an example
- [core/SELF-IMPROVEMENT.md](core/SELF-IMPROVEMENT.md) — how the harness grows by itself
- [recipes/README.md](recipes/README.md) — what the agent proposes when an occasion comes up
- [templates/](templates/) — file templates
- [CHANGELOG.md](CHANGELOG.md) — changes to the kit
- [BENCHMARK.md](BENCHMARK.md) — a small pilot: the same tasks with and without the core

## Why English

The kit is in English because models, especially smaller ones, follow English instructions more reliably. The agent still talks to you in your own language.

## По-русски

Обвязка для ИИ-агента: правила, журналы и привычки, с которыми работа с моделью становится предсказуемой. Агент ставит её сам и дальше достраивает: записывает свои ошибки, регулярно разбирает их и превращает повторяющиеся в правила, а постоянно нарушаемые правила — в проверки. У каждого правила есть объяснение простым языком: что делается, зачем и что вы получаете. База на английском, потому что модели, особенно слабые, лучше следуют английским инструкциям; с вами агент говорит на вашем языке. Чтобы поставить, скажите агенту фразу из раздела «How to install».

## AI involvement

The texts were written with the help of AI models (Claude) and checked by a second model and by the author. The rules come from the author's real work with agents.

## License

Texts — [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) ([LICENSE](LICENSE)). Code, if any appears — MIT.

The project's name is not affiliated with Anthropic, OpenAI or other providers; their names are mentioned only to describe compatibility.
