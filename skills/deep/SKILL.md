---
name: deep
description: >-
  Comes up with new features for the current project, backed by thorough market research with parallel research agents: it reads the project, researches 8–12 comparable products and competitors and their features, gathers what the project's users struggle with from reviews, forums and issue trackers, and writes a prioritised feature report as a Markdown file in the repo. Takes considerably longer and uses more tokens than /feature-research:quick. Manual only: run it when the user types /feature-research:deep, optionally followed by a focus such as a user group or product area.
argument-hint: "[focus, e.g. 'admins' or 'mobile app']"
disable-model-invocation: true
---

# Feature research: deep

Run the feature research workflow in **deep** mode: launch parallel subagents for the competitor and user research, as the workflow describes. If this environment cannot launch subagents, tell the user and do the deep research yourself.

- Focus from the user: `$ARGUMENTS` (empty means general research).
- Workflow: read `${CLAUDE_PLUGIN_ROOT}/references/workflow.md` and follow it from step 1.
- Report template: `${CLAUDE_PLUGIN_ROOT}/references/report-template.md`.
