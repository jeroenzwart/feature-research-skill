---
name: deep
description: >-
  Comes up with new features for the current project, backed by market research with parallel subagents: it reads the project, researches 8–12 comparable products and competitors and their features, gathers from reviews, forums and issue trackers what the project's users struggle with, and writes a prioritised feature report as a Markdown file in the repo. Takes considerably longer and uses more tokens than /feature-research:quick. Runs only on /feature-research:deep, optionally followed by a focus such as a user group or product area.
argument-hint: "[focus, e.g. 'admins' or 'mobile app']"
disable-model-invocation: true
---

# Feature research: deep

Read `${CLAUDE_PLUGIN_ROOT}/references/workflow.md` and follow it from step 1, in **deep** mode: parallel subagents do the competitor and user-voice research. If you cannot read that file or the report template below, stop and say so. If this environment cannot launch subagents, follow "Without subagents" in step 4 of the workflow.

- Focus from the user: `$ARGUMENTS` (empty means general research).
- Report template, for step 6: `${CLAUDE_PLUGIN_ROOT}/references/report-template.md`.
