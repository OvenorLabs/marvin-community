<div align="center">

<img src="docs/logo.svg" width="96" alt="Marvin">

# Marvin

**Your LLM's exoskeleton.**

It is a script that sets up, inside your project, the notes, the memory and the commands that let
your AI coding assistant work task by task, using the cheapest model that can handle each step.

Built for Claude Code, and it works with Codex and Agy. In Codex, Agy, Cursor, Copilot and others you
get the `AGENTS.md` and the note base, without commands or automatic memory.

<p>
<img src="https://github.com/claude.png?size=96" width="44" alt="Claude">&nbsp;&nbsp;&nbsp;
<img src="https://github.com/openai.png?size=96" width="44" alt="OpenAI">&nbsp;&nbsp;&nbsp;
<img src="https://github.com/google-antigravity.png?size=96" width="44" alt="Antigravity">
<br>
<sub><b>Claude Code</b> · <b>Codex</b> · <b>Agy</b> (Antigravity CLI)</sub>
</p>

[![tests](https://github.com/OvenorLabs/marvin-community/actions/workflows/teste.yml/badge.svg)](https://github.com/OvenorLabs/marvin-community/actions/workflows/teste.yml)
![node](https://img.shields.io/badge/node-%E2%89%A518-339933?logo=node.js&logoColor=white)
![deps](https://img.shields.io/badge/dependencies-0-success)
[![license](https://img.shields.io/badge/license-MIT-blue)](LICENSE)

**English** · [Português](README.pt-BR.md)

</div>

- **One source of truth.** Everything durable lives in `AGENTS.md`; each tool gets a short pointer, so copies never drift apart.
- **Memory in git.** What your agent remembers lands inside the repository, as plain markdown, and stays when you switch tools.
- **Cost routing.** Each stage of a task goes to the cheapest model that delivers the same result.

## Quick start

```bash
# see what it would do, writes nothing
npx github:OvenorLabs/marvin-community --dry-run

# set up the current project
npx github:OvenorLabs/marvin-community --tools=claude,codex
```

To keep the `marvin` command on your PATH: `npm i -g github:OvenorLabs/marvin-community`.

<img src="docs/demo.svg" alt="marvin running on a fresh Node project" width="820">

## Before you run it

It also touches things outside the files it creates (`--dry-run` shows the plan):

- **Memory:** Claude Code's memory for the project moves into the repository. In a public repository, check it before committing.
- **Model:** without a `model` set, Claude Code starts opening the project on Sonnet.
- **Session start:** the hook written to `.claude/settings.json` carries no path of your machine. marvin notes where it is in `~/.marvin-community`, and the hook runs that copy, or the one on your PATH.
- **Downloads:** if missing, it installs graphify, a map of the code, and adds [ECC](https://github.com/affaan-m/ECC), a catalog of third-party agents.

## What it creates

```
your-project/
├── AGENTS.md          source of truth
├── CLAUDE.md          adapter, one per tool you pick
├── .claude/           team, skills and commands
└── .marvin/
    ├── Contexto/      what the project is
    ├── Planejamento/  what is being done
    ├── Releases/      what shipped, with evidence
    └── Memoria/       where you left off
```

## Everyday commands

| Command | What it does |
|---|---|
| `marvin --status` | dashboard: what is active and what is next |
| `marvin --status --html` | the same, as a page |
| `marvin --us <path>` | open a unit of work |
| `marvin --check` | check that the memory link is healthy |

Every flag, the design decisions and the diagnostics are in the **[full reference](docs/reference.md)**.

## Community edition

This is the free, MIT edition, frozen at 3.6.0 and receiving bug fixes. The `marvin-kb` package on npm is now only a notice, so where the script suggests `marvin-kb`, use the GitHub address above. New features are being built separately at Ovenor Labs.

## Requirements

Node 18 or newer and git, with no package dependencies. Works on Windows, Linux and macOS. For the code map, `uv` (Python); for the agent catalog, the `claude` command. If one of the last two is missing, it warns you and goes on.

## Tests

```bash
node teste.mjs
```

876 checks, no dependencies.

## Contributing

Bug reports are welcome in the issues.

## License

[MIT](LICENSE)
