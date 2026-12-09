# Elixir Ecosystem Skills

A curated collection of production-ready [Agent Skills](https://agentskills.io/) for Elixir, OTP, Phoenix, and Ecto engineering. Compatible with `npx skills add` across AI coding agents (Antigravity, Claude Code, Cursor, Codex, GitHub Copilot, and more).

## Installation

Install all skills from this repository:

```bash
npx skills add knevan/elixir-ecosystem
```

Or install a specific skill:

```bash
npx skills add knevan/elixir-ecosystem --skill elixir-idiomatic
```

## Available Skills

| Skill | Description |
| :--- | :--- |
| [`elixir-idiomatic`](./skills/elixir-idiomatic/SKILL.md) | Idiomatic Elixir, OTP concurrency, BEAM security, ExUnit testing, and Phoenix/Ecto/Req/Oban backend best practices using progressive disclosure. |

## Repository Structure

```text
elixir-ecosystem/
├── LICENSE
├── README.md
└── skills/
    └── elixir-idiomatic/
        ├── SKILL.md                        # Core invariants, pitfalls, defaults & verification loop
        └── references/
            ├── elixir-idiomatic.md         # Deep reference: Core Elixir, OTP, performance, security & ExUnit
            └── backend-phoenix.md          # Deep reference: Phoenix contexts, Ecto, DB, Req, Oban & telemetry
```

This repository uses the multi-skill `skills/` layout so additional specialized skills (e.g., `phoenix-liveview`, `oban`, `ash`) can be added alongside `elixir-idiomatic` in the future.

## Design Philosophy

- **Progressive disclosure:** `SKILL.md` stays compact (~100 lines) with hard invariants, classic LLM Elixir pitfalls, everyday defaults, and a verification checklist. Deep domain references live in `references/` and are loaded on demand.
- **Nuanced, production-tested guidance:** Focuses on real BEAM and PostgreSQL/Ecto trade-offs rather than dogmatic rules.
- **Zero project lock-in:** Uses generic examples (`MyApp`, `:my_app`) so the skill works cleanly across any Elixir repository.

## License

Apache-2.0. See [LICENSE](./LICENSE) for details.
