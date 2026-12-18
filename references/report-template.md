# Report template

Translate the headings into the report's language. Keep the order. Leave out a section only when it would be empty, and then say why in one line.

```markdown
# Feature research: <project> — <focus or "general">

<date> · mode: <quick|deep>

## Summary
3–5 sentences: what the market looks like, the biggest gap, the top 3 ideas, and the most promising new idea.

## The project today
- **What it is:** one sentence.
- **User groups:** per group, what they want to get done.
- **Current features:** short list grouped by area.
- **Constraints:** stack, platform, stage, anything that limits ideas.
- **Already planned:** open issues and roadmap items, and a list "looks built, can be closed" with the code that shows it.

## Market
### Competitors and alternatives
| Name | Type (direct / indirect / open source) | Target users | Positioning | Source |
|---|---|---|---|---|

### Feature matrix
| Area | Feature | <project> | <competitor 1> | <competitor 2> | … |
|---|---|---|---|---|---|
Legend: ✓ has it · ~ partly · ✗ proven absent · – not found in the code (this project only) · ? not visible in the sources

### Trends
What competitors shipped recently (from changelogs), with sources. Without changelogs: the direction their positioning suggests, labelled as such. Also ownership and status changes (discontinued, acquired, new owner), with sources.

## Users and their needs
Per user group, a table of the main pain points and wishes: the need, the number of distinct sources that mention it, and the source keys. Per group, one line on how strong the evidence is.

## Gap analysis
- **Table stakes missing:** …
- **Differentiators within reach:** …
- **White space:** …
- **Deliberately not:** competitor features that don't fit, and why.

## Feature ideas
Ranked, highest priority first. One block per idea:

### 1. <Feature name> — <gap | new>
- **Origin:** gap (competitors have it: source keys) or new (nobody offers it: the angle it came from and the novelty check)
- **For whom:** user group
- **Problem:** what it solves
- **Evidence:** market and user signals, with source keys; for a new idea, the user need it rests on
- **Impact:** high / medium / low, with a one-line reason
- **Effort:** S / M / L (estimate), parts of the codebase it touches
- **Fit:** why it suits this project
- **First step:** the smallest version worth building

## Quick wins
Ideas with high impact and effort S, listed in one line each.

## Open questions
What the research could not settle, and how to find out.

## Sources
All sources by key (E1, S1 …), with URL and the date they were read. With more than about 150 sources, group them per prefix and give the read date once at the top instead of on every line.

Prices and quotes were read through summarising fetches; check them at the source before using them outside this report.
```
