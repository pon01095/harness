---
name: brainstorm-harness
description: Deeply explore the problem a new harness project will solve, then write PRODUCT.md in cwd for /init-harness to consume. Use when starting a new project from a vague idea — before /init-harness, not in place of it.
---

# /brainstorm-harness

Walk the user through a structured exploration of the *problem* a new harness project will solve, and capture the result as `PRODUCT.md` in cwd. This runs **before** `/init-harness`. It does not bootstrap anything — that is `/init-harness`'s job. It produces a single artifact that `/init-harness` will consume.

## Preconditions

- `cwd` is an empty folder, or contains only `.git/` and/or `PRODUCT.md` (re-running to refine). If anything else is present, abort and list what is there — do NOT overwrite a bootstrapped workspace. In particular, if `ORCHESTRATOR.md`, `CLAUDE.md`, `.harness/`, or any feature folder already exists, refuse and tell the user this folder is already bootstrapped.
- If `PRODUCT.md` already exists in cwd, ask the user: "`PRODUCT.md` exists. Refine the existing one, or start over?"
  - **Refine** — read the file and use its current values as starting context for the dialog. The user can keep, edit, or replace each answer.
  - **Start over** — back up the existing file to `PRODUCT.md.bak` (overwriting any previous backup) before running the dialog from scratch.

## Step 1 — Dialog (one question at a time)

Ask these 8 questions in order. **One at a time.** After each answer, paraphrase what you heard back to the user in one or two sentences and ask "did I get that right?" before moving on. For questions 3 and 4, do follow-up probing as described — keep pushing until the answer is concrete.

### Q1. Target User

> "Who is this for? One person (you), a specific team, or external users? If multiple personas exist, name and prioritize them."

Capture verbatim. If the user names multiple personas, ask which is primary.

### Q2. Problem (one sentence)

> "Describe the painful thing this will fix, in one sentence. If you can't compress it to one sentence, that's a signal the problem isn't well-defined yet — let's iterate."

If the answer runs to several sentences, reflect back the longest sentence and ask: "is that the core, or is there a tighter version?" Loop until a single sentence emerges.

### Q3. Scenarios

> "Describe a typical situation where this problem actually happens. Narrative form — what triggers it, what the user is trying to do, where it goes wrong."

**Follow-up probing:** if the first answer is abstract or generic (e.g. "when developers want to do X", "users get confused by Y"), respond with:

> "Can you give me a real example from this week or last week — concrete actors, files, commands? What were the exact steps that led to the pain?"

Keep probing until you have 1–2 scenarios with concrete actors, names, and triggering actions. Capture these verbatim — do not paraphrase them away.

### Q4. Ideal Experience

> "Walk me through the 5-step user journey when this tool works perfectly. Step 1: user does X. Step 2: ..."

**Follow-up probing:** if the user gives 2–3 vague steps, ask:

> "What does step 3 actually look like — what does the user see, click, or type? What's the concrete observable?"

Push until each of the 5 steps has a concrete observable (a screen, a command output, a file appearing, a notification). If the user genuinely cannot articulate 5 steps, capture what you have and note in the output that the ideal experience is underspecified.

### Q5. Problem Boundary

> "Which adjacent problems look similar but are *out of scope* for this tool? The point is to force explicit exclusion."

Offer 3–4 multiple-choice examples typical of the inferred domain, **plus** a free-form "other" option. You will have to infer the domain from Q1–Q4 answers. Example domain guesses:

- For a developer tool: "(a) IDE replacement, (b) full CI/CD platform, (c) code review automation, (d) refactoring assistant, (other)"
- For a personal productivity app: "(a) calendar replacement, (b) full email client, (c) habit tracker, (d) note-taking app, (other)"
- For an internal team tool: "(a) HR system, (b) full project management, (c) chat replacement, (d) wiki, (other)"

The user can select multiple. The goal is a clear list of "things this is NOT."

### Q6. North Star

> "Name one principle that, if violated, makes this product fail. Not 'fast and easy' — a specific principle like 'never block the user's main editor flow' or 'every action is undoable within one step'."

If the user gives a vague answer ("it should be intuitive"), push back once: "intuitive is a measurement, not a principle. What specifically must always be true?" Capture the final principle verbatim.

### Q7. MVP Scope

Two parts, asked together:

> **Part A — In v1:** "Bullet list of capabilities that must be in version 1 for this to be useful at all."
> **Part B — Explicitly out of v1:** "Bullet list of things you might be tempted to build but will NOT build for v1. Be specific — vague exclusions don't help. 'No mobile app' is better than 'keep it simple'."

If Part B is empty or vague, probe: "what's the most tempting feature you're going to leave out?"

### Q8. Risks & Assumptions

> "What unverified bets is this project making? What could cause it to fail or get abandoned? List 2–3."

Examples to offer if the user is stuck: "users will actually adopt it," "the API we depend on won't change," "the problem is real enough to justify the effort," "we'll have time to maintain it."

## Step 2 — Summarize back

Print a compact summary of all 8 captured items in numbered form. Ask:

> "Look right? (yes / edit <N> / start over)"

- `edit <N>` → jump back to question N, re-ask it, then return here.
- `start over` → discard captured answers and return to Step 1.
- `yes` → proceed to Step 3.

Loop until the user says yes.

## Step 3 — Write PRODUCT.md to cwd

Write `PRODUCT.md` to cwd using this exact template (substitute captured content):

```markdown
# Product: <name from dialog or "TBD — set in /init-harness">

**Brainstormed:** <YYYY-MM-DD>

## Target User
<verbatim from Q1>

## Problem
<one-sentence from Q2>

## Scenarios
<narrative form from Q3 — include all follow-up details, preserve concrete actors and verbatim phrasing>

## Ideal Experience
<5-step journey from Q4 — each step on its own line, numbered>

## Problem Boundary
**In scope:**
- <items the user explicitly included>

**Out of scope:**
- <items the user explicitly excluded from Q5>

## North Star
<from Q6 — the principle verbatim>

## MVP Scope
**In v1:**
- <items from Q7 part A>

**Out of v1:**
- <items from Q7 part B>

## Risks & Assumptions
- <items from Q8>

## Notes
<any additional context the user volunteered that didn't fit a section, or "(none)" if nothing extra>
```

**Product name rule:** the dialog does not explicitly ask for a product name. If one emerged naturally (the user referred to "the X tool" or "Project Y" by name), use it in the title. If no clear name emerged, set the title to `# Product: <TBD — set in /init-harness>` exactly — `/init-harness` will resolve the placeholder during its own dialog and rewrite the heading.

## Step 4 — Next-step suggestion

After writing the file, print to the user:

```
PRODUCT.md written to <absolute path to PRODUCT.md>.

Next: run /init-harness in this folder. It will detect PRODUCT.md and:
- Pre-fill the project name and goal from your brainstorm
- Use the Scenarios + Ideal Experience as context when proposing feature splits
- Skip dialog questions whose answers are already in PRODUCT.md

If you want to think more before bootstrapping, that's fine — PRODUCT.md will sit here until you're ready.
```

**Do not auto-invoke `/init-harness`.** The user runs it themselves when ready.

## Failure modes

- **cwd contains anything other than `.git/` and/or `PRODUCT.md`** → abort. List the unexpected entries and tell the user this skill is only for fresh folders or refining an existing brainstorm. Do not delete anything.
- **User abandons dialog mid-way** (says "stop", "abort", "let me come back later", or otherwise signals exit before Step 2 completes) → save the partial answers to `PRODUCT.md.draft` in cwd using the same template, with `<unanswered>` placeholders for questions not yet reached. Add a top-of-file note: `> Draft — questions <N..M> not yet answered. Re-run /brainstorm-harness to resume.` Do not write `PRODUCT.md` itself.
- **Write failure** (filesystem error, permission denied) → report the OS error verbatim; do not silently swallow.
