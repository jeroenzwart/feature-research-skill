<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="brand/png/lockup-horizontal-on-dark.png">
    <img src="brand/png/lockup-horizontal.png" alt="feature-research" width="420">
  </picture>
</p>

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

1. Reads the project: README, docs, manifests, changelog, routes and screens, open issues, and earlier feature-research reports, so a second run builds on the first.
2. Shows you in a few lines what it thinks the project is, who uses it and which categories it will search, asks which competitors you already know, and waits for your confirmation.
3. Researches competitors from their own feature, pricing and changelog pages, and user pain points from reviews, forums and issue trackers. Every claim gets a source.
4. Builds a feature matrix and classifies the gaps: table stakes, differentiators, white space, deliberately not.
5. Invents features nobody offers yet, from the users' problems instead of competitors' feature lists, and checks each one for novelty.
6. Checks every idea against your code, so it doesn't propose what already exists or is being built.
7. Writes the report with ranked ideas, each with the user group, the evidence, impact, confidence, effort, the riskiest assumption with the cheapest way to test it, and a first step.

For a private project nothing that identifies it leaves your machine: searches and research-agent briefs use the generic product category, never your project's or company's name or details from your code.

## Requirements and cost

- Web search and fetch must be available; without them the plugin stops instead of guessing from memory.
- `gh` or `glab` is optional and used to read issues. Connectors for Jira, Zendesk or Linear are used when present.
- Quick takes roughly 15–25 research calls. Deep launches 5–7 research agents of about 25 calls each and uses several times the tokens.
- It writes one Markdown file and commits nothing.

## Install

```bash
claude plugin marketplace add jeroenzwart/feature-research-skill
claude plugin install feature-research@feature-research-marketplace
```

Or from a local checkout:

```bash
claude plugin marketplace add ./feature-research
claude plugin install feature-research@feature-research-marketplace
```

To try it without installing: `claude --plugin-dir ./feature-research`.

## Contributing

Issues and pull requests are welcome. The whole method lives in `references/workflow.md`; if a run went wrong, describe what happened and which line of the workflow should have prevented it.

## License

MIT
