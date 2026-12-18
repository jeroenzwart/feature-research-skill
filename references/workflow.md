# Feature research workflow

Find features worth building for this project. A good idea here is one that a real user group needs, that the market shows is valuable (or that nobody offers yet), and that fits what the project is and how it is built. An idea list without that evidence is just brainstorming; the research is what makes this workflow worth running.

## 1. Mode and focus

The skill that loaded this file sets the mode (quick or deep) and passes the user's focus (a user group, a product area, a question such as "what would make teachers pay?"). With a focus, keep the whole run aimed at it; without one, research the project in general.

| | Quick | Deep |
|---|---|---|
| Competitors | 5–8, researched yourself | 8–12, one subagent per 2–3 competitors |
| User voice | a few searches | a dedicated subagent: reviews, forums, issue trackers |
| Time | roughly 15–25 research calls | considerably longer and more tokens; say so at the start |

## 2. Understand the project

Read before you search. Look at, as far as they exist: README and other docs, `CLAUDE.md`/`AGENTS.md`, `package.json`/`composer.json` and similar manifests, the changelog, ADRs and specs, routes/screens/commands (the real feature surface), open issues (`gh issue list` / `glab issue list` when a remote exists), and any project notes or memory you already have about it. Skip generated folders such as `node_modules`, `vendor`, `dist` and `coverage`.

Count all issues, not only the first page of results: for example `gh issue list --state all --limit 500`, or `glab issue list -P 100` and again with `--closed`. When you search the code from zsh, quote glob patterns (`grep -r --include='*.ts'`) or run the command in bash, because zsh expands an unquoted `*.ts` itself and the search then breaks or finds nothing.

The product can be bigger than this repo. Check for an ecosystem or architecture document, git submodules, and sibling folders that belong to the same product; otherwise features that live in another repo show up as missing in the project's own column of the matrix.

Find out where feature requests and support tickets live (Jira, Zendesk, Linear and the like) and read them through a connector when one is available. The project's own tickets are stronger evidence than reviews of competitors. If they are out of reach, list that under Open questions.

From that, work out:

- **What it is**: the category in plain words ("a quiz buzzer system for pub quizzes", "a workforce scheduling app for retail"). This is the term you will search with.
- **Who uses it**: the user groups, with what each group is trying to get done.
- **Current features**: a short inventory, so you don't propose what already exists.
- **Constraints**: stack, platform, hardware, team size, stage (hobby, internal tool, commercial product). An idea that ignores these is not useful.
- **Already planned**: roadmap items and open feature requests, so you can build on them instead of repeating them. Check every open issue against the code: is it already built? Backlogs lag behind the code, and a list of issues that look built and can be closed is a useful result of its own.

## 3. Confirm in a few lines

Show the user 3–5 lines: what you think the project is, the user groups, the competitor categories you plan to search, and the mode (quick or deep). Ask whether that is right (use AskUserQuestion when available) and wait. A wrong category wastes the whole research phase, so this check is cheap insurance. Adjust and continue after the answer.

Add to the same question what you could not settle yourself in step 2:

- if you found more than one repo: which of them count as the product, because only those fill its column in the matrix;
- the ticket system you found, with its URL, so the user can confirm it instead of asking where it is; if you found none, ask where feature requests and support tickets live;
- separately: informal channels you cannot read (chat, Teams, conversations), so the user knows which requests the report misses and can add them;
- if the project is private or internal: the privacy rule from step 4 in one line ("I will search with the generic category, without your name"), so the user can name anything else that must stay out of the searches.

## 4. Research the market

**Privacy first.** If the project is private or internal (no public repo, company code, client names), search with the generic category, never with the project's or company's name, code, client names or other details from the repo. The search engine does not need to know whose project this is.

### Competitors and comparable projects

Find three kinds: direct competitors (same job, same users), indirect alternatives (what people use instead, including spreadsheets or manual work), and open-source projects in the same space. Useful searches: "best <category> software", "<category> alternatives", "<known competitor> vs", comparison and review sites (G2, Capterra, AlternativeTo, Product Hunt), GitHub topics and awesome-lists.

For each chosen competitor, take features from their own feature, pricing and changelog pages, not from memory: products change, and an invented feature in the matrix sends the whole analysis the wrong way. Note:

- the features, especially the ones in paid tiers (what people pay for is a strong signal of value);
- the newest changelog entries (where the market is heading); without a public changelog, infer direction from positioning and recent announcements, and label it as such;
- who they target and how they position themselves;
- ownership and status: whether the product is being discontinued, was acquired or changed owner, because a competitor that is winding down is no direction to follow.

### Users and their needs

Look for what the user groups struggle with, in their own words: reviews of competitors (the complaints in 2–3 star reviews are the best source), Reddit and other forums, app store reviews, feature requests in competitors' issue trackers, and the project's own issues. Record the pain point, which group has it, and the source. Start with sources that can usually be fetched: Google Play and other app stores, Trustpilot, the app stores of partner platforms, vendor community forums and blog posts by users. APIs work where the web pages don't: Hacker News through the Algolia API (`hn.algolia.com/api/v1/search`), GitLab issues through their `discussions.json`, GitHub issues and discussions through `gh`. Reddit, G2, Capterra, GetApp, TrustRadius and Atlassian Community block automated fetching; don't spend fetches on them, use at most what search snippets show, and mention in the report which sources were out of reach.

### Deep mode: parallel subagents

Launch the subagents in one message so they run at the same time. Give each one a self-contained brief: the category in generic terms (keep the privacy rule above), the user groups, the focus, the competitors it must cover, and what to return. Ask for a compact result (about 700 words per competitor), a source URL on every claim, "(snippet only)" on claims not confirmed on a fetched page, and a list of what it could not reach.

Give each agent exactly one source-key prefix (E, S, P …) and ask it to cite as E1, E2 … with a key list of URL and read date at the end. Write in the brief: "use only this prefix, also when you cover more than one product", because an agent that takes the next letter for its second product collides with another agent's keys. The report reuses these keys, because renumbering 60+ URLs by hand is where citations go wrong.

Before launching, list the project's core features from the inventory in step 2. Give that list to every competitor agent, so the matrix comes straight from their answers instead of being reconstructed from prose afterwards.

- competitor agents: per competitor, a mark per core feature (✓, ~, ✗ or ?, each with a source key), the features it has beyond the list, the positioning, paid-tier features, latest changelog themes, and ownership or status changes;
- user-voice agent: the source hints from "Users and their needs" above, so it doesn't waste calls on blocked sites; pain points and wishes per user group, each with a short quote or paraphrase and a source key; per user group, also how strong the evidence is (number of independent sources), so a lopsided picture is visible instead of hidden in the totals.

While they run, do nothing that overlaps with their work. Write each agent's report to a file in your scratchpad or a temporary folder as soon as it arrives: a long run can compress your context before you write the final report, and the agents' detail is then lost. Check their results for claims without a source and drop those.

If a user group has weak evidence (fewer than 3 independent sources), launch a focused follow-up agent for that group, or list it explicitly under Open questions. Otherwise the ideas for that group rest on guesses without anyone noticing.

## 5. Analyse

1. **Feature matrix**: rows are features grouped by area, columns are this project and the competitors. Mark ✓ (has it), ~ (partly), ✗ (proven absent), – (not found in the code; this project's column only) or ? (the sources don't show it). Use – or ? rather than guessing ✗. With more than about 7 competitors, split the matrix per competitor type so it stays readable.
2. **Classify the gaps**:
   - *table stakes*: most competitors have it and this project doesn't; users expect it;
   - *differentiators*: few competitors have it, users value it;
   - *white space*: a clear user need that nobody solves well;
   - *ignore*: things competitors have that don't fit this project's users or goals. Say why, because knowing what not to build is also a result.
3. **Generate ideas from the gaps** and the user needs: what competitors have, adapted to this project's users.
4. **Invent what nobody offers yet.** Gap ideas only catch up with the market; the ideas that set a project apart come from the users' problems, not from competitors' feature lists. Use several of these angles, because each one finds different ideas:
   - *make the problem disappear*: for each strong pain point, ask what would remove it instead of making it easier;
   - *unfair advantages*: what only this project can do with its data, hardware, place in the user's day or integrations;
   - *invert a shared assumption*: what every competitor takes for granted (a setup step, a role, a manual check) and what happens without it;
   - *cross-domain transfer*: how another field solves a similar problem (games, logistics, healthcare, consumer apps);
   - *new capabilities*: what has recently become cheap or possible (AI, sensors, offline sync, a platform API) applied to the user's job;
   - *the work between tools*: what users still do by hand, in a spreadsheet or on paper around the product.
   Ground every invented idea in a user need you found, so it is new but not random. Then do a quick novelty check: search whether someone already offers it; if so, it is a gap idea, not a new one. Aim for at least 3 new ideas in the report, so the catch-up work does not crowd them out.
5. **Prioritise** each idea on:
   - *impact*: how many users of which group, how painful the problem is;
   - *evidence*: how strong the market and user signal is (cite it); for new ideas, the strength of the user need, since there is no market proof yet;
   - *effort*: S/M/L, estimated from the actual codebase (name the parts it touches);
   - *fit*: does it suit what the project is and wants to be.
   Rank by impact and evidence against effort, without ranking a new idea down only because nobody offers it yet. Prefer 8–15 well-founded ideas over a long list.
6. **Check each idea against the code** before it goes in the report: does the project really lack it, and which files would change? Docs can be behind on the code, and a proposed feature that already exists costs the report its credibility. Make the check verifiable:
   - search for a feature you know exists in the same way; if that finds nothing either, the search is broken and its empty results prove nothing;
   - look at open feature branches and worktrees too (`git branch -a`, `git worktree list`), because a feature under construction is not a gap;
   - call something absent (✗) only with proof, such as the place in the code where it would have to be; otherwise it is "not found in the code" (–).

Keep facts and guesses apart: a claim from a source gets a source key (in quick mode, number your own sources S1, S2 …); a claim you only saw in a search snippet, not on the fetched page, is marked as such; your own estimate is labelled as an estimate.

## 6. Write the report

Write the report in the language the user is speaking with you. Follow the report template whose path the skill gave you.

Save it in the repo at `docs/feature-research/YYYY-MM-DD-<slug>.md` (today's date, slug from the focus or "general"). If the repo already keeps such documents somewhere else (a `specs/` or `docs/ideas/` folder, for example), follow that convention instead. Don't commit it; the user decides that.

## 7. Wrap up in chat

Give a short answer: the path to the report, the top 3–5 ideas with one line each on why, and the open questions you could not settle (for example, a competitor whose features were behind a login). Don't paste the whole report into the chat.
