# Changelog

## 0.3.1

- Deep mode without subagents is defined: the user chooses in the step 3 confirmation between quick mode and a deep run in batches, with the same budget, key prefix and scratchpad rule per batch.
- At most two follow-up agents per run for user groups with weak evidence.
- Both entry points read the workflow first and stop if the workflow or the report template cannot be read.

## 0.3.0

- Evidence rules (core-feature checklist, source keys, snippet marking, weak-evidence threshold) now apply to quick mode too.
- The feature matrix merges what competitors have beyond the project's own features into shared rows, so gaps show.
- A second run reads earlier reports and never overwrites one.
- The privacy rule covers fetched URLs, subagent briefs and internal tickets in the report, and treats a project as private unless it is verifiably public.
- Ideas get a confidence level, a riskiest assumption with the cheapest test, and (for commercial products) who would pay. Fit is a gate instead of a score.
- Guidance for libraries and CLIs, projects without users, monorepos, non-software projects and sessions without web access.
- The code check runs before prioritising.
- Two more invention angles (non-users, extreme users) and a recorded novelty check.
- The report opens with an "Ideas at a glance" table and has sections "Since the previous report" and "Method and limits".
- Deep mode confirms the competitor list first and gives each agent a research budget.

## 0.2.0

- Invention step for features nobody offers yet.
- Fixes from two real deep runs: multi-repo products, own tickets as evidence, a verifiable code check, source keys per agent, blocked review sites.

## 0.1.0

- First version with `/feature-research:quick` and `/feature-research:deep`.
