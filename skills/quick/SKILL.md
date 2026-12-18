---
name: quick
description: >-
  Comes up with new features for the current project, backed by a focused market research pass: it reads the project, researches 5–8 comparable products and competitors and their features, looks at what the project's users struggle with, and writes a prioritised feature report as a Markdown file in the repo. Manual only: run it when the user types /feature-research:quick, optionally followed by a focus such as a user group or product area. For a thorough run with parallel research agents, use /feature-research:deep.
argument-hint: "[focus, e.g. 'admins' or 'mobile app']"
disable-model-invocation: true
---

# Feature research: quick

Run the feature research workflow in **quick** mode: research the competitors and users yourself, in this session, without subagents.

- Focus from the user: `$ARGUMENTS` (empty means general research).
- Workflow: read `${CLAUDE_PLUGIN_ROOT}/references/workflow.md` and follow it from step 1.
- Report template: `${CLAUDE_PLUGIN_ROOT}/references/report-template.md`.
