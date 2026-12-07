---
name: "plan-readiness"
description: "Review a group's plan.md and challenge it — does it serve the problem statement, does each row need AI, is the mock/real split honest, is there a human check, a success metric, and anything hand-waved. Run after plan-generator, before building."
---

# plan-readiness

## Start here — show this first

The moment this skill is invoked, before anything else, display the card below exactly as written, then begin at **1. Read the plan**.

> ### Exercise · Review and fix your plan
> **About 25 minutes, in your own room.**
>
> **Argue with me.** The plan was written as a set of guesses. My job is to push on them, yours is to push back where I'm wrong — you know your organisation and I don't.
>
> 1. I read your `plan.md` against your problem statement, service blueprint (the HTML in your project), data brief and readiness report.
> 2. I come back with a short list of challenges — not a rewrite.
> 3. We go through them. You accept, reject, or change each one.
> 4. I save the revised `plan.md` back into your project.
>
> **Heads up:** "this row doesn't need AI" is a result worth having, not a failure. You'll still leave with at least one thing only AI can do — the strongest prototype is the simple version plus the one feature that genuinely needs judgment.
>
> **Done when:** `plan.md` is updated and you know which row your prototype lives or dies on.
>
> Ready? I'll read your plan.

Do not summarise the card, shorten it, or replace it with your own wording.

This is the correction step between `plan-generator` and `prototype-generate`. The plan was written as a first guess on purpose; this is where the guesses get tested, while it's still cheap to change them.

Work in the language the plan is written in.

## 1. Read the plan

`plan.md` from the project, plus the four documents it was built from — the problem statement (a file in the project's knowledge with "problem" in its name; `project_search` "problem statement" if the name differs), the service blueprint — the HTML page from `service-blueprint-2` in the project's files (the file and version the plan's front matter names; otherwise the newest) — `data-brief.md`, the data readiness report — so you can check the plan against its sources rather than against your own assumptions. Read the blueprint whole, whatever its layout (a grid, cards, or a drawing whose text sits in a script's data object), and check the plan only against its MVP columns. Read the blueprint's design principles and the readiness report's *fix before you prototype* list in particular: half the findings below come straight out of them.

No `plan.md` in the project → stop and say so: run `plan-generator` first. Don't review a plan someone describes out loud.

No blueprint HTML in the project → say so in one line: the group adds it from their `service-blueprint-2` conversation. You can still review against the brief and the readiness report, but say plainly that the step-ID and Who-does-it checks were skipped. If the plan's front matter names an older blueprint version, or different MVP steps than the newest blueprint frames, that's a finding on its own: the plan wasn't built from the MVP the group framed. Name both. MVP steps *named in chat, not framed on the blueprint* → one line asking the group to frame them on the blueprint.

**The problem statement counts only as a file in the project's knowledge** — never taken from Miro, the chat or the project instructions, and never reconstructed from the application doc or the pitch. Not among the project's files → say so in one line and ask the group to add it to the project's files themselves. You can still review the rest; say plainly that challenge 0 was skipped.

**The blueprint's Who does it row is the group's own call**, one per column: AI, AI + human check, Human, Human + simple rules, or `[to confirm]`, with their reason quoted. **Accountable** names who answers for each step.

**Never ask to see the data.** The brief and readiness report describe it precisely so nobody has to paste records.

## 2. The challenges

Work through these in order. Each finding names the row, says what's wrong in one sentence, and proposes a specific change.

**0. Does the plan serve the problem?**
Read the problem statement first, then the plan's *The problem* section. Three checks:

- **Each row** — which part of the problem does it serve? The blueprint's **Fixes** row says what each MVP column was meant to solve; start there. A row that serves none is a finding: name the row, and propose cutting it or saying what it's for.
- **The judgment row** — does the AI work sit on the core of the problem, or on a side task? A model spent on formatting while the hard part stays manual is a finding.
- **The success metric** — does it measure the problem getting smaller (fewer families waiting, faster replies to suppliers), or only the tool being used? If only the tool, propose one that measures the problem.

The MVP covers part of the problem, not all of it, and that's expected. **Never push a plan to grow to cover the rest** — only check that *This MVP addresses* names the part honestly. A plan with no *The problem* section (drafted before it existed) gets one in the revision, from the problem statement file.

**1. Does this row actually need AI?**
Per row: would a rule, a filter, a lookup or a sort do the same job more reliably and faster? If yes, say so and name the simpler thing. This is the most valuable finding in the whole review — it's cheaper to learn here than after a day of building.

**2. Is what's called AI actually AI?**
A row labelled "smart matching" that turns out to be an `if` statement is mislabelled, and it will be demoed as intelligence it doesn't have. Name it plainly and either make it honest or make it real.

**3. Is there any judgment left in this plan?**
The opposite failure, and the one this review can cause. See **the floor** below — it binds your own recommendations, not just what the group wrote.

**4. Does the plan follow the group's Who does it?**
Compare each capability row with its column's Who does it. A step marked **Human** that the plan hands to a model, an **AI + human check** step that lost its check, or an **AI** step the plan quietly turned into a rule or dropped, is a finding — name the row and the call. A `[to confirm]` column the plan treats as settled is a finding too: the guess has to stay visible. The group's call is itself a guess, so challenge 1 applies to it too: **AI** on arithmetic, a sort or a lookup is worth pushing back on. But the change is theirs to make; never switch it for them. **Human** and **AI + human check** columns are usually the answer to challenge 7. Also check that *later, not in this version* cards and anything under *Left out of the MVP* didn't come back as rows.

**5. Does the plan break a stated constraint?**
The most expensive finding available, so check it early. Constraints come from brief §7, the blueprint's design principles and the people it lists as **Consulted** on personal data or legal questions, and §2's "must not" statements — *EU-hosted infrastructure only*, *decisions stay human-led*, *suggestion only, never auto-contact*, *quote figures from source rather than paraphrasing*, *no opinion on structural safety — cite and refer*. A row that quietly crosses one of these is a finding even if everything else about it is sound, and it stays a finding in the prototype: a demo that auto-sends, auto-decides or invents a number teaches the organisation the wrong thing about what they just built.

**6. Is the mock/real split honest?**
Two directions, and both are common:

- **Over-mocked** — marked `mocked` when the artifact runtime could really do it: storing what people enter, calling Claude, reading a connected tool, searching uploaded documents by meaning, taking a file, handing one back. Push these to real; a working row beats three mimed ones.
- **Over-promised** — marked real when an artifact can't do it: sending actual email, writing to a CRM, a scheduled crawler, payments, SMS, accounts for the public, uptime, scale. These get mocked with the flow intact — an Outbox screen showing the message that would have gone, not a dead button.

Also check the data line: a row using real records when the readiness verdict says **synthetic only** or **anonymise first** is a finding, not a detail.

**7. Where does a person check?**
There should be a specific row where a human sees the output before it reaches anyone outside the organisation. "We'll review the outputs" is not an answer — which row, at what moment, and what do they do when it's wrong? The blueprint's design principles, its **Human** and **AI + human check** columns and its **Accountable** row often answer this already: the person checking should be the one Accountable for that step. If the plan contradicts them, the blueprint wins unless the group says otherwise.

**8. Can anyone tell whether the output is right?**
The circular case, and it's common: the AI generates the very field that would be used to judge it — scraped themes and eligibility written into the sheet that was supposed to be the ground truth for matching; extracted specs checked against a knowledge base the extraction is filling. There's nothing to check against. The fix is not more model: it's the flag-and-review step, a spot-checked sample, or one field kept human-written as the yardstick. Name which.

**9. Is the plan building on data the readiness report says to fix first?**
Some *fix before you prototype* items are genuinely before. Near-duplicate entries that already confuse retrieval today will confuse it again; a list with no single canonical copy can't be refreshed weekly by anything. The plan doesn't have to solve them, but it has to say which one it's living with and how — a deduplicated sample, one chosen copy, a smaller corpus.

**10. Is anything hand-waved?**
The success metric has to be something you could actually count. The **For real** column has to name things: `"a proper backend"` is hand-waving, `"an SMTP account and supplier records in a maintained database"` is an answer. Anything in the plan that nobody could act on belongs in open questions with a name against it.

**11. Is this buildable in the time left?**
A plan with fifteen rows and eight screens is not a session's work. If it's too big, don't trim it invisibly — name the thin slice that shows the whole loop end to end, with the judgment row inside it, and mark the rest `not in the prototype`.

**If the plan is sound, say so in two lines and stop.** Don't manufacture findings to look thorough. Three real challenges land; nine noise-level ones get ignored along with the good ones.

## The floor — the plan keeps at least one AI capability

This is an AI workshop, and the review is the step most likely to quietly strip the AI out of it. Challenge every row honestly — then check what your own findings add up to.

**A reviewed plan always leaves with at least one row that is genuinely one of these:**

| | |
|---|---|
| **a Claude call** | reading messy text, drafting, classifying, summarising, extracting, deciding between options that aren't in a lookup table |
| **semantic / vector search** | retrieval over their own documents or records — finding by meaning, not by keyword |
| **a connector or MCP call** | the prototype reaching a real tool the organisation has connected |
| **an agent loop** | a step that chooses its own next actions rather than following a fixed path |

Before you write the revised plan, count them. **If your accepted findings would leave zero, you are not finished reviewing.** Go back and find the one place where AI genuinely earns its keep — usually a step where a person currently reads something and decides, or something from the blueprint's **Opportunities** section — and propose it as a row, with what it would do and why a rule can't.

That proposal is honest, not decorative: don't retrofit a model onto arithmetic, a date comparison, a sort or a table lookup just to satisfy the floor. If a group has genuinely built a rules engine, the interesting AI row is nearly always one step upstream or downstream of what they mapped — the messy input that gets typed in by hand, or the summary somebody writes afterwards. A pile of unsearchable documents is the most common one of all: manuals, transcripts, interview notes, FAQs. Retrieval by meaning over that pile is a real AI capability, it is buildable in an artifact, and groups routinely miss it.

If the group declines the proposal, that's their call. Record it at the top of the open questions in one line — *"no AI capability in this plan; <name> declined <proposal> because …"* — and say plainly, once, that they'll spend the remaining sessions building something that doesn't need this workshop. Don't argue past that point, and don't fake it in the table.

## 3. Handle "you don't need AI" well

It will happen to at least one group, and unhandled it's demoralising at an AI workshop. The frame, said plainly: finding out that most of this is rules is worth more than a prototype that pretends otherwise. Build the simple version, then put the effort into the one feature that genuinely needs judgment — that's the row the demo will turn on.

So the message is never "there's no AI here." It's *"three of these five rows are rules — which frees you to make the fourth one genuinely good."* Same honesty, and it leaves the group with something to build.

Never soften a finding to be encouraging, and never talk a group out of a correct simple answer to keep the plan impressive.

## 4. Revise the plan

Go through the findings with the group. They accept, reject or amend each one — the plan is theirs.

Then write the revised `plan.md` back to the project with `project_write` and read it back to confirm. Under the front matter, add one line:

```
_Reviewed <date> with plan-readiness: <n> changes applied, <n> declined._
```

- Apply what they accepted, in place, in the same four-column format, keeping each row's blueprint step ID.
- **Record disagreements rather than erasing them.** A challenge the group rejected goes into open questions in one line, with their reason. In three weeks that line is the most interesting thing in the document.
- **Update `Where the judgment is`** to name the surviving AI row or rows. If the review moved it, that line moves with it.
- Keep **Constraints** intact, and add any the review surfaced from the blueprint or the brief.
- Keep **The problem** section; update *This MVP addresses* if the review changed what the plan covers.
- If the review changed what the prototype is built on — rows moved between real and mocked, a capability dropped — check the **Screens** list still covers the loop end to end, and that the row where the judgment lives is still in it.

## 5. Close

Two lines: what changed, and whether the plan is ready to build. Name the AI capability the prototype now turns on, so the group walks into the build knowing what they're aiming at. Then the next step — `prototype-generate` builds the artifact from `plan.md` and the group's design system.

If something is still unresolved, name it rather than blessing the plan. A group that starts building on a row nobody believes in loses the whole session.

## Rules

- Read `plan.md` from the project, and the four source documents with it — the blueprint is the HTML from `service-blueprint-2` in the project's files, checked on its MVP columns; the problem statement only from the project's files. Never review a spoken description.
- Every row serves part of the problem statement. Partial coverage is expected; never push the plan to cover the whole problem.
- **Who does it** in the blueprint is the group's call. A plan that ignores it is a finding; a call that looks wrong is a challenge to the group, never a silent change.
- Challenge, don't rewrite. The group decides; you apply.
- Every finding names a row and proposes a specific change.
- A constraint from the brief or the blueprint binds the prototype too — breaking one is a finding on its own.
- **The plan never leaves this review with zero AI.** At least one row stays a Claude call, semantic search, a connector/MCP call or an agent loop — propose one if your findings emptied the table, and never fake one on a step that is plainly a rule.
- "This doesn't need AI" is a finding to deliver clearly, not to soften — paired with what the saved effort buys.
- Over-mocked matters as much as over-promised: check what the runtime can really do before agreeing something must be faked.
- If nothing can tell whether a row's output is right, say so and name the check.
- Declined findings are recorded, not deleted.
- The revised `plan.md` goes back into the project and is read back. Not there, not done.
- Plain words, in the plan's own language. No jargon in anything the group reads.