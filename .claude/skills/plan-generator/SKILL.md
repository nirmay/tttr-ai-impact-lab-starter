---
name: "plan-generator"
description: "Generate plan.md for an AI Impact Lab group from their problem statement, service blueprint (the HTML from service-blueprint-2, MVP framed on it), data brief and readiness report — the capability / technology / prototype / real table that prototype-generate builds from."
---

# plan-generator

## Start here — show this first

The moment this skill is invoked, before asking anything else, display the card below exactly as written, then begin at **Step 0**.

> ### Exercise · Generate your plan
> **About 50 minutes, in your own room.**
>
> **The plan is a guess you commit to, then correct. The review corrects it — you don't have to get it right first time.**
>
> 1. Four documents have to be in your project's files: your **problem statement**, your **service blueprint** (the HTML file from `service-blueprint-2`, with your MVP framed on it), your **`data-brief.md`**, and your **data readiness report**. If one is missing I'll send you back to get it — the plan is only as good as they are.
> 2. I'll read all four first, and only ask what they don't already tell me.
> 3. I'll turn the MVP part of your blueprint into a table of capabilities — one row per backstage step, four columns. Where your **Who does it** row says AI, Human or AI + human check, I follow your call; everywhere else I take a first guess at the technology myself.
> 4. I save the result as `plan.md` in your project.
>
> **Done when:** `plan.md` is in your project and every row has something in all four columns.
>

Do not summarise the card, shorten it, or replace it with your own wording. After showing it, wait for the user's answer before continuing.

This produces `plan.md` — the document the rest of the workshop runs on. A group runs it once, in session 2, after they've framed their MVP on the blueprint with `service-blueprint-2` and the blueprint's HTML is in the project's files. `plan-readiness` challenges it, `prototype-generate` builds from it, and `prototype-summary` writes the session-4 one-pager out of it.

The people running it are non-technical, in groups of 1–3, with roughly one mentor per three groups. Nothing in the conversation should need a technical mentor to unblock it.

**Write `plan.md` in the language the data brief is written in.** Groups work in Spanish, French and English; a plan in a language half the team reads slowly is a plan nobody revisits.

## Step 0 — all four documents, in the project

This skill has four required inputs, each the output of an earlier exercise. Check the project before anything else: `project_info` lists its documents and files, `project_search` finds them when the names differ.

| Required | Recognise it by | Produced by |
|---|---|---|
| the **problem statement** | a file in the project's knowledge with "problem" in its name — any format (a CSV exported from Miro, markdown, PDF, doc) | the Lab's problem-statement exercise; the group uploads the final version |
| the **service blueprint** — an HTML file | an `.html` file among the project's files, usually with "blueprint" in its name, whose page has numbered step columns, a Backstage lane and the three lines; after Phase 2 it also has **Who does it**, RACI rows and an MVP frame | `service-blueprint-2` |
| **`data-brief.md`** | ten numbered sections, field dictionary at §5 | `data-brief-builder` |
| the **Data Readiness Report** | a rating per dimension, and a verdict: use directly / anonymise first / synthetic only | `data-readiness-interview` |

**The blueprint is the HTML page in the project's files.** `service-blueprint-2` draws it; the group saves it into the project. Look in `project_info` for `.html` files, open them, and keep the ones that are a service blueprint. Then:

- **Several blueprint files** → use the newest: the highest *Version* in the page header, then the latest date in the header or the file name. If two map different users (a different *User profile* in the header), ask which one the prototype serves. Say in one line which file you used. **The same version in two layouts** (a table and a flow drawing that says it has the same content) → read the table, where the text sits in the page, and use the drawing only to check it; if they disagree, say where.
- **An unfilled template** (`[Phase]`, `[Solution name]`, empty lanes) or a page with no Backstage lane → the blueprint is missing.
- **A screenshot, PDF, CSV, Miro export or a description in chat** → not the blueprint; ask for the HTML.
- **No MVP frame on it** → not missing, but rows wait: see *Which columns: the MVP frame*.

**`synthetic_data.csv` is optional** — the output of `synthetic-data-generator`. Look for it among the project's files too, with its data dictionary and README; if it's there, use it (see *In the prototype*). If it isn't, carry on — never stop or send the group back for it.

**If any of the four is missing, stop there.** Name what's missing, name the skill that makes it, and send them back:

> I need four documents in your project before I can write a plan, and <what's missing> isn't there yet:
> — **your problem statement** → add the final version from the problem-statement exercise to your project's files yourself (I can't take it from Miro or from this chat)
> — **your service blueprint as HTML** → open the conversation where you ran `service-blueprint-2`, download the blueprint as an HTML file and add it to your project's files (no blueprint at all yet → run `service-blueprint-2` first)
> — **`data-brief.md`** → run `data-brief-builder`
> — **data readiness report** → run `data-readiness-interview`
>
> Save it into your project, then come back to me.

Do not offer to carry on with three out of four, do not reconstruct a missing document from the conversation, and do not accept a spoken summary in place of one. The plan is what three sessions and the final handover run on; built on a blueprint nobody wrote, it is worse than no plan. While they're missing, the one useful thing you can do is explain what each of those skills will ask them for.

**Found, but not in the project** — attached to this chat, pasted into the conversation, sitting on disk, or living in an artifact → **save it into the project first**, then carry on. Use `project_write`: the blueprint's HTML **verbatim** as `service_blueprint.html` (never redraw, tidy or regenerate it — save the page exactly as `service-blueprint-2` made it; if it lives in an artifact whose source you can't see, ask the group to download it as HTML and add it to the project themselves), the brief as `data-brief.md`, the readiness report as `data-readiness-report.md`. Say in one line what you saved. A document that exists only in a conversation is gone by session 3, which is the entire reason this step exists.

**Except the problem statement — never save it yourself.** Only a file already in the project's knowledge counts: not Miro, not a paste or attachment in this chat, not the project instructions, and never a reconstruction from the application doc or the elevator pitch. Not among the project's files → it's missing; stop and ask the group to add it.

**Never ask to see the data itself.** These groups hold beneficiary, patient and household records. The brief exists so nobody has to paste them. If someone pastes real records anyway, don't use them — say the brief is enough and carry on.

### Reading the problem statement

Find it among the project's files: `project_info` for a file with "problem" in its name, then `project_search` for "problem statement". Formats and columns vary by team, so match by meaning. Take four things: **who is affected**, **the problem**, **why it matters** (what happens today), and **what success would look like**, if it says. If the project instructions also hold a version, read both; if they disagree, say so in one line and use the file.

It is the test every row is checked against, **not a source of rows** — rows still come only from the backstage lane. The MVP addresses part of the problem, not all of it: name which part, and never grow the plan to cover the rest.

### Reading the service blueprint (HTML)

**Read the whole file, as source** — not a search snippet. `service-blueprint-2` draws each blueprint a little differently, so read by meaning and never assume one layout:

- **A grid of cells** (the skill's own template): the header cells are the step columns; each row starts with a label cell (User actions, Frontstage, Backstage …); dark full-width bars are the three lines; small full-width headings group *Analysis* and *People, AI and responsibility*.
- **Cards or a custom layout**: the same lanes and columns, styled differently. A cell can hold several cards: each card is one action, like one item in a semicolon list. Lane labels can be split or short (a *Frontstage* label with *People* under it, then a row labelled only *Technology*).
- **Drawn with JavaScript or SVG**: the text sits in arrays and objects inside a `<script>`, and the drawing itself carries almost none. Read them: a list of step names (the columns), a list of lanes with ids, a list of who-does-it values in column order, and the cards, often keyed by lane letter and column number (`B3` = the lane with id `B`, column 3). Arrows between cards are flow, not content.

A card may carry a short second line or a bold label (`Open: how long a period?`, `[to confirm how]`, `later, not in this version`): see *Markers* below. A card marked quiet, or reading *Nothing visible yet*, is an empty cell.

Only text the page shows counts, plus the class names that mark a card or a column (`mvp`, `tbc`, `later`). Ignore the rest of the styling, code comments and placeholders like `[Phase]`.

**The header** gives the solution name, the *User* (or *User profile*) mapped, sometimes a *Person served*, the state and the *Version*: write them into the plan's front matter. It may also say in words which columns the MVP covers. Some blueprints also print the problem statement on the page. That is context only; the problem statement file still rules, and if the two differ, say so in one line.

| Lane in the blueprint | In this plan |
|---|---|
| User actions *(above the line of interaction)* | **screens** — what the user sees and does |
| Person served — a second party, above User actions (e.g. *Donor experience*) | **screens** only if that person uses the prototype; otherwise context for the user's screens |
| Evidence / Physical evidence / Time | context for the screens — what each step shows or produces |
| Frontstage *(above the line of visibility)*, or Frontstage — technology | **screens** — what the interface shows back |
| Frontstage — people | **human touchpoints**, not screens: a person's step in the flow |
| Backstage *(above the line of internal interaction)* | **capability rows** |
| Support processes | the systems behind a row — Technology and **For real** |

Match lanes by their role, not by exact spelling: blueprints rename lanes, add lanes and run from four to a dozen step columns.

### Which columns: the MVP frame

Rows and screens come **only from the columns framed as the MVP**. Find the frame:

- **The template marks MVP columns with the class `mvp`** on the header cell and on every cell in the column. The "· MVP" label is added by styling, so it isn't in the text: look for `mvp` in the class names.
- **Said in words** in the header, the key or a note (*"MVP framed: onboarding (column 0) and internal admin (columns 2–4)"*): the clearest source. Use it first and check it against the drawing.
- **Drawn by a script**: a rectangle and a label (*"MVP: internal admin"*) placed around columns by code. The label text is in the page, but which columns it covers may only be in the code (the header cells it measures). Read it there; if the words and the code disagree, ask.
- **Other layouts** draw a box, section or outline labelled MVP around columns, or carry it in the data object (`mvp: true`, a list of MVP steps).
- **Two or more frames** → take them all, in column order, and name each in the plan. Columns between two frames stay out (frames around 0 and 2–4 leave column 1 out).

Read the notes and panels under the drawing too, by meaning rather than by title: **Left out of the MVP**, **Not drawn here**, anything *kept out for now* → *Out of scope*; **Variants not mapped here**, or other users or donor types that "follow as variants" → *Out of scope*, as variants; **Still open**, **Open decisions** → *Open questions*; a note like **Who does it so far** → the reasons behind the Who does it row.

**No frame** → the MVP hasn't been scoped on the blueprint. Don't pick the columns yourself. Offer two ways on:

> Your blueprint doesn't show which steps are the MVP yet. Best: go back to your `service-blueprint-2` conversation, do "Scope the MVP", and save the new HTML into your project. If time is short, tell me the step numbers here and I'll use them.

Steps named in chat → use them, write *MVP steps named in chat on <date>, not framed on the blueprint* into the front matter, and add *frame the MVP on the blueprint* to the open questions.

Columns outside the frame are never rows or screens. Their notes can still be read as context.

**The step columns are labelled, and the labels matter.** Real blueprints use `0. Source settings`, `A1. Add opportunity + first enrichment`, `D1. Org-specific match (after A1/A2 and on filter change)` — an ID, a name, and sometimes a trigger condition in brackets. **Carry the step ID into every capability row** (`A1 · Classify the input as a funder or a specific call`) so the plan and the blueprint stay traceable to each other all the way to the handover. The bracketed conditions say when a step runs — keep them; they decide what the prototype has to trigger.

**Backstage cells are dense.** One cell routinely holds six or eight actions separated by semicolons: *"Classifies input; finds missing sources; subscribes to newsletter if enabled; scrapes site/social/newsletter; splits into one row per opportunity; fills objective fields only; flags all as AI-generated."* Split on semicolons first, then on commas and "and then". Skip `n/a` cells.

**Then check the count.** A mechanical split of a ten-step blueprint can produce thirty rows, which no group can build in two sessions and nobody will read. **Keep the table to about a dozen rows.** Over that, collapse to one row per blueprint step, with the sub-actions summarised in the Capability cell, and say in one line that you did. Losing granularity is fine; losing the shape of the service is not.

**Read every analysis row, panel and note, whatever it's called.** Blueprints carry *Fixes*, *Moments of truth*, *Redundancies*, *Opportunities*, *Design principles* and others, as rows under the lanes or as panels listing items by column number (`0`, `3`, `5–6`). Read them for the MVP columns:

- **Fixes** — which part of the problem statement the column solves. The MVP columns' Fixes are the plan's *This MVP addresses*; a framed column with an empty Fixes cell, or one whose Fixes says it is *not in the problem statement*, is worth one line to the group.
- **Moments of truth** — where the prototype has to feel good. Note it and mark the row.
- **Design principles / rules** — these are **constraints, and they are load-bearing**. *"Facts are reviewed before being trusted; judgments are labelled as AI opinion and not reviewed"* is the human-check answer, already written. *"Stays suggestion-only, never auto-contact"* and *"out of scope (Prototype 2)"* are the out-of-scope answer. Read this section before asking the group anything.
- **Opportunities / Redundancies** — ideas and observations, never rows on their own. Park what the group wants under *Added after the blueprint*.

**Who does it — the group's own call, one per column.** The *Who does it* row (sometimes a *Who:* line under each step heading) says who does each step, with the team's reason quoted beside it. A column can carry several tags (*Human* + *AI nudges*; *AI* + *Needs a technical partner*): read them together. It covers the whole column: when a column's backstage splits into several rows, every row carries it, unless the wording splits the work itself (*"AI drafts, coordinator approves"*).

| Who does it | Technology starts from |
|---|---|
| **AI** | an AI option (a Claude call, retrieval, a connector, an agent loop — pick the fitting one), marked `group: AI`. If the step is plainly a rule (arithmetic, a date comparison, a sort, a lookup), keep the group's call but name the simpler option beside it — `Claude call (group: AI) — a lookup would do this`. `plan-readiness` argues it next |
| **AI + human check** | the model drafts or proposes, a person confirms. Say which part is which in the Capability cell, and name the person from *Accountable*. Their check is a step on the page |
| **Human** | `person — no AI (group: human)`; In the prototype says where they do it on the page (a review, approve or edit screen). These are the first answer to *where does a person check*: confirm rather than ask |
| **Human + simple rules** | a rule or fixed workflow, with a person deciding: `rule (group: human + rules)` |
| other wording (*AI nudges*, *AI suggests*, *Human: fundraiser writes*) | read it by meaning and quote it: `Claude call (group: "AI nudges")` |
| **Automated (rule or AI)** | automated, but rule versus model not decided: your guess between the two, exactly as below, marked `group: automated — rule or AI open` |
| a tag ending *later* (*Human + simple rules, later*) | the column is later, not in this version: *Out of scope* |
| `[to confirm]`, or no Who does it row at all | your guess, exactly as below, marked `group: not decided` |

**Needs a technical partner** beside a column → that row's **For real** says so, and *Maintained by* carries it as an open point.

Never silently overrule the group's call. Where you'd disagree, keep it in the table and put your reason next to it.

**RACI rows**, where the blueprint has them:

- **Accountable** → the person who checks (Part 1, question 2) and the first candidate for *Maintained by*.
- **Responsible** → should match Who does it; where it doesn't, say so in one line.
- **Consulted** on personal data, legal or safety → **Constraints**.
- **Informed** → who hears about the outcome; a notification screen only inside the MVP.
- `[unknown]` → an open question, never a blocker.

**Markers on cards and cells** carry over. They are short bold labels or second lines on a card, often with a class too (an amber or orange dashed `tbc`, a grey dashed `later`). Read their words by meaning:

- `[to confirm]`, `[to confirm how]`, **open decision**, **Open: …** → keep the step, flag the row `[to confirm]`, and add the question to *Open questions* in its own words.
- **later, not in this version**, **kept out for now** → *Out of scope*, not a row, even inside the MVP frame.
- **before switching on** → conditions that must hold before that part goes live: **For real**, and *Constraints* where they limit what the prototype may do.
- **partly exists: gaps to write** → part of the step exists already: **For real** names what exists and the gap.
- an approval or choice still pending (*likely Claude: approval pending*) → *Open questions*, and **Constraints** if the build depends on it (for example, which AI service may be used).

**Support Processes often already names the technology** — *"classification + extraction LLM (EU-hosted)"*, *"matching/reasoning LLM"*, *"scrape infra"*, *"Sheets API"*. Where it does, the Technology column starts there rather than from a guess, and any hosting or sovereignty requirement it names goes into **Constraints**.

### Reading `data-brief.md`

Ten numbered sections. The headings may be in Spanish, French or English — match by position and content, not by the English words.

| Section | Used for |
|---|---|
| 1 Summary, 2 Purpose | the "what we're building" paragraph and the one thing it must do |
| 2 *what a bad output looks like*, and what the system must **not** decide | the human-check answer and half the out-of-scope line |
| 3 Sources — *what happens today when it is wrong* | the human check that already exists; usually keep it |
| 4 Volume and growth | whether a step fits in a prompt or needs retrieval |
| 5 Field dictionary | what data appears on screen, and **For real**. Cite it; never copy it in |
| 6 Known quality issues | **For real**, and often the honest failure mode |
| 7 Sensitivity, legal, access | whether a row may touch real records — and **Constraints** |
| 8 Prototype versus production | seeds columns three and four — start there |
| 9 Open questions | copied forward |

Three things to take seriously in a real brief:

- **§2 often states what the system must not do.** *"The system informs but does not decide whether the shelter is a good fit; on structural safety it only quotes the knowledge base and refers to the technical advisor."* That is simultaneously the out-of-scope line, the human check, and a constraint on the Technology column.
- **§5 is not always a table of records.** It can describe a knowledge base — FAQ entries, manual chunks, video clips, with fields like `key_info` and `media_ref`. Read "records" throughout this skill as "records or documents".
- **§8 often names the exact prototype dataset** — *"215-row synthetic dataset (seed 42)"*, *"one pilot manual, 7 pages"*. Use it verbatim in **In the prototype**; it's what the group will actually load.

### Reading the Data Readiness Report

Take the verdict — **use directly** / **anonymise first** / **synthetic only** — which sets the data source on every row touching records or documents.

Ratings are per dimension and often hedged: `Ready`, `Needs work`, `Blocker — unknown, worth establishing`, `Needs work / Blocker`. **Treat any mention of Blocker as a blocker** and name it in the plan's open questions.

The *fix before you prototype* list matters more than it looks. Some items are genuinely before: *"deduplicate the 70 FAQs — near-duplicates already confuse retrieval today"*, *"pick one canonical copy before building the pipeline"*. Building retrieval on data known to break retrieval repeats the failure with more steps. Put those in open questions **and** on the affected row's **For real** cell, and say in one line which one would bite first.

## Part 1 — what the documents can't tell you

Five things decide the plan. Most are already answered in the four documents — the problem statement usually settles who it's for (1) and what success means (3). **Work them out first, then ask only for what's genuinely missing** — usually one short round, sometimes none. Never more than three questions at a time, and re-asking something they already wrote down is how a fifty-minute block becomes ninety.

1. **Who uses this, how often, on what device.**
2. **What happens when it gets something wrong, and where a person checks** before anything reaches someone outside the organisation.
3. **One success metric** — "we'll know it works because…"
4. **What's explicitly out of scope.**
5. **Who maintains it afterwards** — may be `deferred to S4`; never let it block the document.

Where a document answers one, carry it over out loud rather than asking: *"your data brief says a coordinator checks these by hand on Fridays — is that still the plan here?"* One line, easy to correct.

Number 2 is the one never to assume silently. The blueprint's **Who does it** and **Accountable** rows, its design principles and brief §2–§3 usually answer it; confirm in a sentence. If they don't, ask it on its own, against a real step from their blueprint — *"if the matching picks the wrong supplier, who notices?"* For NGO work it's the most important design question on the page, and the answer becomes a row in the table.

Plain words throughout: "where does a person need to check the answer before it goes out?" not "define your human-in-the-loop checkpoints."

If a group stalls, write your own answer in marked `[assumed — confirm]` and keep moving. A flagged assumption beats a blank.

### Constraints — collect them, they bind the build

Briefs and blueprints carry hard requirements that decide what may be built at all: *EU-hosted infrastructure only*; *partnership decisions stay human-led*; *quote figures from source, never paraphrase*; *suggestion only, never auto-contact*; *no opinion on structural safety — cite and refer*. Collect them from brief §7, blueprint design principles, the people the blueprint lists as **Consulted** on personal data or legal questions, and §2's "must not" statements, and put them in the plan under **Constraints**. They are not background: `plan-readiness` checks the plan against them, and a prototype that breaks one is worse than no prototype.

## Part 2 — the four-column table

| Capability | Technology | In the prototype | For real |
|---|---|---|---|

**Rows come from the Backstage lane of the MVP columns**, split and capped as described above, each carrying its blueprint step ID. **Invent nothing:** not in the backstage lane, not a row. Anything the group adds goes under **Added after the blueprint**, so the difference between what was designed and what was wished for stays visible.

### Capability

The action as a plain capability, with its step ID: *A1 · Classify the input as a funder or a specific call.* No tool names.

### Technology — your guess, clearly labelled as one

**Fill this column yourself.** Don't hand it back to the group empty and don't write `?`. They are not the ones who know, and a blank column gives the review nothing to challenge. The table carries this line above it, every time:

> **Provisional.** Claude's first guess. `plan-readiness` challenges it next — that is what it is for.

Two short parts per row. First, what kind of step it is — the question the whole workshop turns on:

- **no judgment** → a rule or a fixed workflow
- **judgment, but something must be looked up** → retrieval over their documents or records
- **judgment, and it chooses its own next steps** → an agent loop

Second, how that lands inside claude.ai: a Claude call from the page, retrieval over uploaded files, a connector or MCP server, stored data, or plain page logic. Where the column's **Who does it** decides it, start from the group's call (see *Who does it*). Where Support Processes already named an LLM or a service, start from that rather than inventing an alternative.

Ask a clarifying question only where the answer would change the guess — *"is the decision the same set of rules every time, or does it depend on the case?"* One or two of these, not a round per row.

#### When it's close, lean AI

(Applies to steps whose Who does it is `[to confirm]` or missing. Decided steps follow the group's call.)

This is an AI implementation workshop. Where a step could plausibly go either way — rules would *probably* cover it, a model would handle the messy cases — **guess the AI version and say what the simpler option was**: `Claude call — a keyword rule might be enough`. The group then builds something they couldn't have built before, and the review has a real question to argue with. Nobody learns anything new from a row that turned out to be an `if` statement.

The tie-break applies to genuinely close calls, not to everything. Arithmetic, date comparisons, sorting, sending on a schedule, looking up a value in a table — these are rules, and dressing them as AI teaches the wrong lesson and makes the prototype slower and less reliable in front of a board. The honest test: *would a sentence of instructions handle every case, or only the tidy ones?* Only the tidy ones → lean AI.

When the review comes back and says a row doesn't need AI, that is still a good result, not a failure — the strongest version is the simple thing plus the one feature that genuinely needs judgment.

#### Before you move on — where is the judgment?

Check the finished column: **at least one row should be doing something only a model can do** (start with the columns marked AI or AI + human check) — reading messy text, drafting, classifying, summarising, searching documents by meaning, deciding between options that aren't in a lookup table.

If none is, don't invent one. Say so plainly, name the step in their blueprint where judgment is actually hiding — usually somewhere a person currently reads something and decides — and offer it as a candidate row for the group to accept or decline. The blueprint's **Opportunities** section is the first place to look. A group that leaves with no AI anywhere in their plan has built a useful tool and missed the workshop; a group that put a model on a date comparison has done worse.

### In the prototype — and the prototype is a Claude artifact

Everything gets built as a published claude.ai artifact, styled with the group's own design system. So this column says which of two things a row is:

**Genuinely built**, using what the artifact runtime gives you — name the one it needs:

| The row needs to… | → |
|---|---|
| keep what people enter, across visits and viewers | stored data |
| show live data from a tool the org has connected | connector / MCP call |
| summarise, classify, draft, decide — the AI part | a Claude call from the page |
| search their own documents or records by meaning | retrieval over uploaded files |
| know who's looking | viewer identity |
| take files in, or hand a file back | file storage / download |

Before writing off a row as impossible, check that table again. The runtime does more than most people expect, and a row that really calls Claude, really stores what people enter, or really reads a connected tool is worth three that mime it.

**Mocked, with the flow intact.** Anything outside the ecosystem — sending real email, writing to a CRM, scraping the open web on a schedule, payments, SMS, public sign-ups — is faked on the page in a way that still shows the step happening. Not a dead button: an Outbox screen listing the email that *would* have gone, with its real generated content; a "last weekly run" panel over a fixed sample instead of a live crawler. Write it as `mocked — <what the user sees instead>`. Mimed steps teach nothing; a preserved flow demonstrates the whole service.

Default the judgment work to genuinely built and the outside-world integrations to mocked, then let the group argue. Brief §8 has already split some of this — start from it, and use the dataset it names.

Every row touching records or documents also carries its data source, set by the readiness verdict: **use directly** → a small real extract · **anonymise first** → anonymised locally before anything leaves · **synthetic only** → `synthetic_data.csv` if it's in the project, and no real record enters the artifact at any point. A readiness report may say *generated data only* — the same verdict.

**Where `synthetic_data.csv` is in the project**, name it in **In the prototype** for every row that touches records — `synthetic_data.csv, 200 rows + 15 awkward ones` — whatever the verdict, unless brief §8 names a different dataset. **Where it isn't**, those rows say `sample records invented from the brief`. If the verdict is *synthetic only* and the judgment row works on records, add one line to open questions: *no synthetic dataset — the AI part will be tested on invented records; consider `synthetic-data-generator` before the build.* Never block on it.

This column is the real/mocked boundary `prototype-summary` reports in session 4. Keep it honest — nobody will be in the room to explain it.

### For real

What this row needs **outside Claude**, named rather than hand-waved: the account, dataset or infrastructure, who maintains it, roughly what it costs, and what the brief says is missing or broken. `"a proper backend"` is not an entry; `"an SMTP account and supplier records in a maintained database — brief §5 has no supplier table"` is.

The standing items belong here too when they apply: accounts for the public, scale, uptime, hosting that satisfies the constraints, and integrations with systems nobody has connected. Pull from brief §4–§7 and the readiness report's *fix before you prototype* list, citing sections rather than restating them — `data-brief.md` is the handover document and must stay the single copy.

## Part 3 — the screens

Three to six, from the User actions and Frontstage lanes of the MVP columns, in step order, one line each: what the user sees and what they do there. `prototype-generate` builds from this list, and the blueprint has already decided it.

If the blueprint is bigger than that — and a ten-step one always is — say which screens make the **smallest version that shows the whole loop end to end** and list what's left out. A complete thin slice teaches more than four half-built screens, and the slice must include the row where the judgment happens, or the demo shows a form with no intelligence behind it.

## Writing the document — into the project

`plan.md` goes into the **project**: never only into the chat, never only into a local file. Write it with `project_write` at `plan.md`, then read it back to confirm it landed. The file is the memory — `plan-readiness` reads it next, `prototype-generate` builds from it the session after, and `prototype-summary` is written out of it. A plan that lives in a conversation is gone by session 3.

```markdown
# plan.md — <group / project name>

_Drafted <date> from the problem statement (<file name>), the service blueprint (<file name>, version <n>, MVP steps <IDs>), data-brief.md and the readiness report. Data verdict: <use directly | anonymise first | synthetic only>. Technology column provisional — Claude's guess, for the review to challenge._

## The problem
<one or two sentences from the problem statement — who is affected and what the problem is>
**This MVP addresses:** <which part of it, in one line>

## What we're building
One paragraph, plain language.
**The one thing it must do:** one sentence.

## Scope
- Who uses it, how often, on what device
- Out of scope
- Success: we'll know it works because…
- When it gets it wrong: … — checked by …
- Maintained by: …

**Constraints** (hold in the prototype too)
- … (EU-hosted only / decisions stay human-led / quote figures, never paraphrase / suggestion only …)

## Screens
1. …

## Capabilities
> Provisional. Claude's first guess — `plan-readiness` challenges it next.

| Capability | Technology | In the prototype | For real |
|---|---|---|---|

**Moment of truth:** <from the blueprint>
**Where the judgment is:** <the row (or rows) only a model can do>

### Added after the blueprint
(only if the group added anything)

## Open questions
Anything marked [assumed — confirm] or deferred, anything still open from data-brief.md §9, any readiness Blocker, and any *fix before you prototype* item that has to happen before this gets built.

## Back to the data brief
(only if the plan contradicted it — what changed, so the group can update data-brief.md)
```

**The exercise is not finished until `plan.md` is in the project.** If the project can't be written to for any reason, say so in one plain line, give them the whole document to save themselves, and don't describe the exercise as done.

The brief is explicitly a first draft that gets revised once the problem is reframed, and it's the session-4 handover. So when the plan shows the brief is wrong — a field that doesn't exist, a volume far larger than stated, a sensitivity call that changed — record it under **Back to the data brief** and tell the group to run `data-brief-builder` again rather than letting the two drift apart.

In chat, report only: that `plan.md` is saved in the project, how many capability rows (and whether you collapsed any), which blueprint file and MVP steps you used, how many rows followed the group's Who does it and where you flagged a disagreement, where the judgment sits, what's genuinely built versus mocked, anything left assumed, and anything sent back to the brief. Do not paste the plan back.

## After

One line: run `plan-readiness` against `plan.md`, revise the Technology column and the mock/real split, then `prototype-generate` builds the artifact from this document and their design system..

## Rules

- All four inputs, in the project, before anything else. One missing → name it, say what makes it, and stop.
- The problem statement counts only as a file in the project's knowledge — never taken from Miro, the chat or the instructions, and never saved by you.
- The blueprint is the HTML page from `service-blueprint-2`, in the project's files: the newest version, read whole, whatever its layout. Rows and screens come only from the columns framed as the MVP; no frame → the group frames it or names the steps, never you.
- **Who does it** is the group's decision for each step: follow it in the table and flag — never silently overrule — where you'd disagree. Accountable is who checks.
- Anything found outside the project gets saved into the project before you use it.
- `plan.md` is written to the project, in the brief's language, and read back. Not there, not done.
- Never ask for the data itself — the brief describes it for exactly that reason.
- Read all four before asking anything — including the blueprint's design principles, which answer two of the five questions. Ask only what they don't settle, three at a time at most.
- Rows come from the backstage lane of the MVP columns and keep their step IDs; screens come from the user-action and frontstage lanes; "later, not in this version" cards are out of scope; nothing is invented.
- About a dozen rows. Past that, one row per blueprint step and say so.
- Constraints get collected and written down. They bind the prototype, not just production.
- Fill the Technology column with your own guess and label it provisional. Never leave it blank.
- Close call → guess the AI version and name the simpler option beside it. Clearly a rule → keep the rule.
- Every plan should have at least one row only a model can do. If it doesn't, say where the judgment is hiding rather than inventing a row.
- The prototype is a Claude artifact. Anything outside the ecosystem is mocked with the flow intact, never mimed.
- No jargon in anything the group reads.
- An assumption written down and flagged beats a blank waiting for certainty.