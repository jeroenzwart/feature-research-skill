# Report template

Translate the headings into the report's language. Keep the order. Leave out a section only when it would be empty, and then say why in one line.

```markdown
# Feature research: <project> — <focus or "general">

<date> · mode: <quick|deep>

## Summary
3–5 sentences: what the market looks like, the biggest gap, the top 3 ideas, and the most promising new idea.

## Ideas at a glance
| # | Idea | Gap / new | For whom | Impact | Effort | Confidence |
|---|---|---|---|---|---|---|
All ideas in rank order. Mark quick wins (high impact, effort S) in bold.

## Since the previous report
Only when an earlier report exists: which of its ideas were built, rejected or are still open, and what changed in the market.

## The project today
- **What it is:** one sentence.
- **User groups:** per group, what they want to get done.
- **Current features:** short list grouped by area.
- **Constraints:** stack, platform, stage, anything that limits ideas.
- **Already planned:** open issues and roadmap items, and a list "looks built, can be closed" with the code that shows it.

## Market
### Competitors and alternatives
| Name | Type (direct / indirect / open source) | Target users | Positioning | Pricing model and what is gated | Source |
|---|---|---|---|---|---|

### Feature matrix
| Area | Feature | <project> | <competitor 1> | <competitor 2> | … |
|---|---|---|---|---|---|
Legend: ✓ has it · ~ partly · ✗ proven absent · – not found in the code (this project only) · ? not visible in the sources

With more than about 7 competitors, split the matrix per competitor type. Leave out rows where every column is ✓.

### Trends
What competitors shipped recently (from changelogs), with sources. Without changelogs: the direction their positioning suggests, labelled as such. Also ownership and status changes (discontinued, acquired, new owner), with sources.

## Users and their needs
Per user group, a table of the main pain points and wishes: the need, how often it comes up, the current workaround, the number of distinct sources, and the source keys. Per group, one line on how strong the evidence is.

## Gap analysis
- **Table stakes missing:** …
- **Differentiators within reach:** …
- **White space:** …
- **Deliberately not:** competitor features and ideas that don't fit, and why.

## Feature ideas
Ranked, highest priority first. One block per idea:

### 1. <Feature name> — <gap | new>
- **Origin:** gap (competitors have it: source keys) or new (the angle it came from, and the novelty check: what was searched, and "new to this category" with source or "found nowhere")
- **For whom:** user group
- **Problem:** what it solves
- **Evidence:** market and user signals, with source keys; for a new idea, the user need it rests on
- **Impact:** high / medium / low, with a one-line reason
- **Confidence:** high / medium / low, from the number and independence of the sources
- **Effort:** S / M / L (estimate), parts of the codebase it touches
- **Who would pay:** only for a commercial product: the segment, and the tier competitors put it in
- **Riskiest assumption and cheapest test:** what must be true for this to work, and how to find out before building
- **First step:** the smallest version worth building

## Open questions
What the research could not settle, and how to find out.

## Method and limits
Mode, number of competitors and sources, sources that were out of reach, internal channels that could not be read, and user groups with weak evidence.

## Sources
All sources by key (A1, U1, S1 …), with URL and the date they were read. With more than about 150 sources, group them per prefix and give the read date once at the top instead of on every line.

Prices and quotes can be paraphrased by the fetch tool; check them at the source before using them outside this report.
```
