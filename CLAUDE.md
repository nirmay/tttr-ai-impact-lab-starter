# Working in this repo

This repo is an AI prototype built by a team in the Tech To The Rescue AI Impact Lab (code-heavy track). The team works for a nonprofit. Most of them are not developers.

## How to talk to the team

- Plain language. No jargon without a one-line explanation.
- Before you change files, say in a sentence or two what you will change and why.
- When you need a decision, ask one question at a time and offer a recommendation.
- If the team says "I don't know", record it as an open question in `NOTES.md` and carry on with a sensible default you name.

### Who "the mentor" is

"A mentor" in this file and in the sessions is a **role, not a title**: a technical expert the team trusts, from inside or outside their organisation. That can be a developer or IT person in the organisation, a technical volunteer or partner, someone on the team with a technical background, or a programme mentor. They need to be able to judge whether the design can be built in two build sessions on a laptop, and whether someone can support the chosen stack afterwards. Ideally it isn't the person who drove the brainstorming, but it can be.

When the mentor's approval is needed and `NOTES.md` doesn't name one, ask who it is and record their name and role under **Mentor**. If the team has no one suitable, suggest they ask the programme facilitators to connect them with a programme mentor.

## The phases, in order

When the team asks what to do next, follow this order:

1. **Design:** `/site-to-design-md` → `design-preview.html` (a plain HTML preview of DESIGN.md) → copy the four documents into `docs/` → `/prototype-phase-readiness` → share the phase's outputs (below).
2. **Plan:** `/plan-generator` → `/plan-readiness` → Superpowers brainstorming for the prototype architecture and stack, approved by the team and a mentor → share the outputs.
3. **Build:** Superpowers writing-plans → subagent-driven-development; `/plan-sync` at the end of each build block → share the outputs.
4. **Review:** act on the review notes → the eval → `/plan-sync` → `/prototype-summary` → make it yours → share the outputs.

Start each skill in a fresh conversation (`/clear`).

### Finishing a phase: share it to your Claude project

A phase is done only when its outputs are in the **Files** section of the team's Claude project on claude.ai. You can't upload there from Claude Code, so prepare everything and ask a person to do the upload. When a phase's last step is done, or the team asks whether they're finished:

1. Copy that phase's outputs into `handin/<phase>/` (`handin/design/`, `handin/plan/`, `handin/build/`, `handin/review/`), overwriting older copies. Keep the original files where they are.
2. If a screenshot is needed, ask a person to take it and save it into that folder with the name given below. Don't continue until it's there.
3. If `NOTES.md` has no Claude project yet, ask for the project's name or link and record it under **Claude project**.
4. List the files in plain language and ask the person to upload them: in claude.ai, open the project, then **Files** (project knowledge) → **Add** → upload the files from `handin/<phase>/`. Replace older versions with the same name.
5. Ask them to confirm it's done. Then add a line to `NOTES.md` under **Shared to the Claude project**, like `Design phase: shared on 2026-12-08`, and commit `handin/` and `NOTES.md` together.

Don't call a phase complete until that line exists. If they can't upload now, say the phase stays open and remind them next time.

| Phase | Files to share |
|---|---|
| Design | `DESIGN.md`; `design-preview.png`, a screenshot of `design-preview.html` in the browser; `phase-readiness.md`, the result of `/prototype-phase-readiness` saved from the chat |
| Plan | `docs/plan.md` (with its "Reviewed with plan-readiness" line); the Superpowers design doc; `NOTES.md` |
| Build | `docs/plan.md` (updated by `/plan-sync`); the Superpowers implementation plan; `main-screen.png`, a screenshot of the main screen only; `NOTES.md` with the review notes |
| Review | `docs/prototype-summary.md`; the latest file in `eval/results/`; `README.md`; `NOTES.md` |

## The files that matter

| File | What it is | Who writes it |
|---|---|---|
| `docs/` problem statement, service blueprint (.html, MVP framed), data brief, readiness report | The team's inputs | Copied in by the team, design phase |
| `DESIGN.md` (top of the repo) | Visual design: colours, type, components. Every screen you build follows it | `/site-to-design-md`, design phase |
| `docs/plan.md` | **What** the prototype does: rows, MVP, who checks what. The document the nonprofit reads | `/plan-generator` and `/plan-readiness`, plan phase |
| Superpowers design doc | **How** it works: screens, data, AI calls, tests. The prototype architecture | Superpowers brainstorming, plan phase, approved by the team and a mentor |
| Superpowers implementation plan | **Today's** tasks | Superpowers writing-plans, build phase |
| `NOTES.md` | Decisions, open questions, review notes, next loop, and what was shared to the Claude project | The team |
| `handin/` | Each phase's outputs, ready to upload to the team's Claude project | Claude, at the end of each phase |

`docs/plan.md` is not the service blueprint. It is made from the blueprint and the other inputs.

When the build changes what the prototype does (a row added or dropped, a different person checks, a new data source), remind the team to run `/plan-sync` so `docs/plan.md` stays true. Cosmetic changes need no plan change.

## Using the TTTR skills in this repo

The TTTR skills in `.claude/skills/` were written for claude.ai projects. Use them as written, with these translations for a repo:

- **"The project"** means this repo, and the team's documents live in `docs/`. Where a skill says `project_info`, `project_search`, `project_read` or `project_write`, list, search, read or write files in `docs/` instead (for example `docs/plan.md`, `docs/prototype-summary.md`). Commit after writing.
- **The service blueprint** is the HTML file from service-blueprint-2 in `docs/`, with the MVP framed. The skills read it directly; the problem statement is a file in `docs/` too.
- **"The prototype", "the published prototype" or "the artifact"** means the code in this repo, run locally. Read the code and tests to judge what is real and what is mocked; never look for a claude.ai artifact.
- **"Build notes"** means `NOTES.md`.
- **Where a skill says to show a card or ask questions first**, do that, in plain language.

### The plan says *what*; brainstorming decides *how*

In this track `docs/plan.md` describes what the prototype must do, not how it is built. The stack, screen layouts and code structure are decided afterwards in Superpowers brainstorming (the prototype architecture). When running `/plan-generator` and `/plan-readiness`:

- **Technology column:** name the kind of capability (a model call, search by meaning over documents, stored data, a connector, a simple rule), not a product, framework or claude.ai feature. Keep the "lean AI, say the simpler option" rule.
- **In the prototype column:** real or mocked, plus the data source from the readiness verdict. Ignore the skill's table of claude.ai artifact features. Judge what can be real by what a small app on a laptop can do: call a model API, store data locally, search local documents, read files. Mock, with the flow intact and labelled on screen, anything that reaches the outside world (sending email or messages, writing to other systems, payments, public sign-ups, scheduled crawling).
- **Screens:** keep the list as the skill writes it, one line each (what the user sees and does), and no more. Brainstorming designs the actual screens.
- **Next step:** where either skill says "next, `prototype-generate`", the next step here is Superpowers brainstorming: *"Use the brainstorming skill to design the MVP in docs/plan.md."* `prototype-generate` is not used in this track.

**Brainstorming starts from plan.md.** Treat its rows, screens, constraints and data verdict as decided: don't ask the team again about anything plan.md already answers. Brainstorming decides how each row is built, the stack and the screen design. If the architecture changes what plan.md says (a row moves between real and mocked, or a screen is added or dropped), update plan.md in the same commit and add a line under its front matter: `_Updated <date> from the prototype architecture._`

After the build starts, `/plan-sync` keeps plan.md in step with the code.

## How the work runs

- **Superpowers is the discipline.** Follow its own flow: brainstorming → writing-plans → subagent-driven-development (tests first) → requesting-code-review → finishing-a-development-branch. Use systematic-debugging when something breaks and verification-before-completion before calling anything done.
- **No code before the design doc is approved** by the team and a mentor.
- In the plan phase, stop after brainstorming has written the design doc. Writing the implementation plan belongs to the build phase.
- One change per prompt where possible. Commit after each working change, with a clear message.
- **Commits:** commit on the current branch; don't create new branches (Superpowers' own separate workspace is the only exception). No "Co-Authored-By", "Generated with" or other Claude or Anthropic credit lines in commit messages or pull requests. The kit's settings switch these off; don't add them by hand.
- **Don't push or suggest pushing.** A fresh clone still points at the starter kit, which nobody can push to. Pushing is only for a team that has moved to its own repo (see the README), and then only when they ask.
- **Runs on a laptop only.** No hosting, no deployment, no cloud setup.

## Stack

The team chooses the stack in the plan phase, during brainstorming, and a mentor approves it. **There is no default: don't recommend one unless the team asks.** Help them choose:

- Ask what languages and tools the team, and whoever will maintain it afterwards, already know. That matters most.
- Lay out two or three options that fit what they told you, each with its trade-offs in plain language: how much there is to learn, how many things there are to start, and how polished the screens will be in two build sessions.
- Whatever they choose must:
  - run on a laptop, started from the README in three commands or fewer
  - be something a person on the team, or a mentor, can support
  - follow `DESIGN.md` for every screen, using its tokens in whatever form the stack takes (CSS variables, a theme file, Tailwind)
  - keep the API key in `.env` and the data rules below

Once chosen, record it here: language and framework for the screens and for the backend, how to run it, and which AI model and API it calls.

_Chosen stack: not chosen yet._

## Data and secrets

- Use only synthetic or anonymised data, as the team's readiness verdict says. Synthetic data lives in `seed/`.
- Never read, copy or write anything in `data/real/`. A hook blocks it.
- The API key lives in `.env`. Never print it, never put it in code, never commit it. Read it from the environment.
- Every AI call: structured output you can check, a human check where the RACI says so, and a visible message when the AI fails or is unsure. If the AI step is mocked, the screen must say so.

## Build items

_Filled in during the review phase: what is mocked or partial, so the next build knows._
