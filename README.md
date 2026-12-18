# feature-research

A Claude Code plugin that comes up with new features for your project, backed by market research.

It reads your project, finds comparable products and competitors and what features they offer, works out who uses your project and what those users struggle with, and writes a prioritised feature report to `docs/feature-research/YYYY-MM-DD-<focus>.md` in your repo.

## Commands

| Command | What it does |
|---|---|
| `/feature-research:quick [focus]` | Researches 5–8 competitors and the user voice itself, in your session. |
| `/feature-research:deep [focus]` | Launches parallel research agents for 8–12 competitors and a dedicated user-voice agent. Takes longer and uses considerably more tokens. |

The focus is optional: a user group (`admins`), a product area (`mobile app`) or a question (`what would make teachers pay?`).

Both commands run only when you type them; Claude never starts them on its own.

## How it works

1. Reads the project: README, docs, manifests, changelog, routes and screens, open issues.
2. Shows you in a few lines what it thinks the project is, who uses it and which categories it will search, and waits for your confirmation.
3. Researches competitors from their own feature, pricing and changelog pages, and user pain points from reviews, forums and issue trackers.
4. Builds a feature matrix, classifies the gaps (table stakes, differentiators, white space, deliberately not), and checks every idea against your code.
5. Writes the report with ranked ideas, each with the user group, the evidence (with links), impact, effort and a first step.

For private or internal projects it searches with the generic product category only, never with your project's or company's name or details from your code.

## Install

```bash
claude plugin marketplace add jeroenzwart/feature-research
claude plugin install feature-research@feature-research-marketplace
```

Or from a local checkout:

```bash
claude plugin marketplace add ./feature-research
claude plugin install feature-research@feature-research-marketplace
```

To try it without installing: `claude --plugin-dir ./feature-research`.

## License

MIT
