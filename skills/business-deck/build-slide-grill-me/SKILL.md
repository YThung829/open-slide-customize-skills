---
name: build-slide-grill-me
description: Author a rigorous business report deck by filling the user's content into a page-role template (produced by `template-from-reference`, or a bundled default if none exists), interrogating the user one question at a time (grill-me method, 5W2H-driven) whenever information is missing or thin, until the deck's information density matches the reference. Use this whenever the user wants to build/draft/turn content into a business presentation, "做一份嚴謹的商業報告投影片", "幫我把這些資料做成簡報", or continues a `template-from-reference` session by asking to actually build the deck. Always run this after a template exists — never skip straight to `slide-authoring` for a business deck.
---

# Build a business deck with grill-me interrogation

This skill's job is narrow: given a page-role template and the user's raw material (notes, data, a rough draft, or just a topic), produce a deck whose **information density and rigor match the reference** the template was built from — not a thin, under-specified version of it. The gap between "user gave three bullet points" and "the reference deck's Data Insight role expects a number, a comparison, and a so-what" is closed by interrogation, not by inventing filler.

Read `../DESIGN_FOUNDATIONS.md` first if you haven't this session. This skill sits between `template-from-reference` (produces the spec) and open-slide's native `create-slide` / `slide-authoring` (do the actual React/JSX authoring) — it does not duplicate either. Its own contribution is the **content-gathering and rigor-enforcement layer** in between.

## Step 1 — Get the template

- If the user names or has just produced a `templates/<id>.md` (e.g. from `template-from-reference` earlier in this conversation), read it.
- If `templates/` has exactly one file, use it without asking.
- If `templates/` has multiple, ask once which to use (or "no template — use the default").
- If `templates/` doesn't exist or is empty, use the bundled default at `references/default-template.md` — a generic rigorous-business-report template (Situation → Complication → Analysis → Options → Recommendation → Next steps) covering the same role/block/language-guide shape a real extraction would produce. Tell the user you're using the default and why, don't silently substitute it.

Either way, the template gives you: the story arc (ordered beats), the page roles that fill each beat, and per-role block templates with expected sentence pattern / density / tone. This is your **target bar** for Step 4.

## Step 2 — Take in what the user already gave you

Read everything the user has already provided — notes, a rough outline, pasted data, existing documents — before asking anything. This is the "facts you can look up yourself" half of the grill-me discipline: don't ask the user to repeat information they already typed, pasted, or attached. If they reference a file, a spreadsheet, or existing slides in this project, read it yourself first.

Map what you have against the template's page roles. For each role, you'll end up in one of three states:
- **Covered** — you have enough to write a block at the template's expected density and rigor. No interrogation needed for this role.
- **Thin** — you have something, but it falls short of the template's bar (e.g. the role expects a number + comparison + so-what, and you only have a vague claim).
- **Missing** — nothing maps to this role at all.

Only "Thin" and "Missing" roles go into Step 3.

## Step 3 — The grill-me interrogation

Five rules govern every question you ask from here on. They exist because a rigorous business deck fails for one of two reasons: either nobody pressure-tested the plan's assumptions, or the user got exhausted by a wall of questions and gave shallow answers to escape it. These rules prevent both failure modes at once.

### 1. Model it as a decision tree, walk every branch

Before asking anything, mentally (or in `references/grill-tree.md` if it's getting long) lay out the deck's content as a decision tree: each "Thin"/"Missing" role is a branch, and within it, sub-claims and edge cases are further branches. A recommendation page, for instance, branches into "what's the recommended option," "what did we reject and why," "what's the cost/timeline," "who owns the next step" — walk all of them, don't stop at the first satisfying answer. The goal is that nothing gets left as a silent, unexamined assumption.

### 2. One question at a time — never a list

Ask a single question, then stop and wait for the user's answer before asking the next one. This is a deliberate difference from open-slide's native `create-slide` skill, which batches several questions into one `AskUserQuestion` call — that works for a handful of independent style choices, but grill-me is doing something different: it's pressure-testing content and decisions in sequence, where each answer can change what the next question should even be. Batching would force you to guess at follow-ups before you have the information to ask them well, and it dumps cognitive load on the user all at once. Use `AskUserQuestion` with a single question per call.

### 3. Facts you can look up — look them up. Only ask about real decisions.

Before turning any gap into a question, check: is this actually unknowable without the user, or could I find it myself? Numbers, dates, and existing content that live in a file, a repo, an attached document, or something the user already said earlier in this conversation are **facts** — go read them, don't ask. Reserve questions for genuine **decisions**: things where two reasonable people could land differently, or where only the user has the authority/context to say (e.g. "should we name the competitor directly or refer to them generically," "is Q3 the ask or Q4," "who's the actual owner of this action item").

### 4. Every question comes with your suggested answer and reasoning

Never hand the user a blank prompt. For every question, propose what you'd put there and say why — based on the template's convention, the surrounding content, or plain business-report convention (e.g. "I'd default to naming a single accountable owner rather than 'the team' — templates in this genre consistently attribute action items to one person. Who should that be for this item?"). This turns the interaction into the user reviewing and correcting a proposal, which is faster and lower-effort than answering from nothing. Use `AskUserQuestion`'s options for this: offer your suggested answer as the first, "(Recommended)" option, plus real alternatives, not just "yes/no."

### 5. No writing until every branch has a resolution

Don't start filling in slide content for a role until its decision-tree branches all have answers — either a user-confirmed decision, or a fact you found yourself. A role that's "mostly done" with one unresolved branch is still not ready to write. This prevents rework: writing early and then reopening a page because a late answer contradicts what you already wrote is worse than asking one more question up front.

### The 5W2H checklist — use it to make sure you're not missing a branch

When you're not sure whether a "Thin" role has more branches to walk, run it through 5W2H and note gaps you find:

| | Question to check | Typical gap it catches |
|---|---|---|
| **What** | What exactly is being claimed/proposed/reported? | Vague claims with no concrete subject |
| **Why** | Why does this matter / why now? | Missing motivation, weak so-what |
| **Who** | Who is affected, who decides, who owns the next step? | Unowned action items |
| **When** | What's the timeline — when did this happen, when is it due? | Missing dates, open-ended timelines |
| **Where** | What scope/market/team/system does this apply to? | Unstated scope, silently assumed to be "everything" |
| **How** | By what mechanism/method will this happen? | Recommendations with no path to execution |
| **How much** | What's the magnitude — cost, size, percentage, headcount? | Claims with no number backing them |

Not every role needs all seven — a Cover page role rarely needs "how much." Use 5W2H as a **coverage check** against the decision tree, not a script to recite verbatim to the user.

## Step 4 — Match the reference's information density

The template's per-role block templates encode a **density bar**: sentence pattern, expected length, whether a number/comparison/so-what is present. Once a role's decision tree is fully resolved, write its content to match that bar — not thinner (a one-line claim where the reference has claim+evidence+implication) and not padded beyond it either. If, after full interrogation, the user genuinely doesn't have enough substance to hit the reference's density for a role, say so plainly rather than inventing filler to reach the bar — a template is a target shape, not a license to fabricate.

## Step 5 — Hand off to slide authoring

Once every role's content is resolved and density-matched, you have a filled outline: role → block → final text (and, per the template's "Visual role" notes, what any chart/icon should be showing). At this point, delegate the actual page-writing to open-slide's native skills:

- Consult **`create-slide`** for the workflow (theme pick, slide id, page count) — but skip its Step 2 clarifying questions where your grill-me interrogation already answered the same ground (aesthetic direction may still need asking; topic, structure, and density do not).
- Consult **`slide-authoring`** for the technical contract (canvas, type scale, vertical-budget math, file structure) when writing `slides/<id>/index.tsx`.

Don't re-derive either of those skills' rules here — read and apply them at this step.

## Anti-patterns

- ❌ Asking a batch of questions in one `AskUserQuestion` call — grill-me is strictly one question, one pause, per round.
- ❌ Asking something you could have found by reading a file, an earlier message, or the project itself.
- ❌ Posing a question with no suggested answer — the user should be reviewing a proposal, not staring at a blank field.
- ❌ Starting to write a role's slide content before all of its decision-tree branches are resolved.
- ❌ Padding thin content with invented specifics (fake numbers, fabricated quotes, invented owners) just to hit the template's density bar.
- ❌ Silently substituting the default template without telling the user no project-specific template was found.
- ❌ Re-deriving `slide-authoring`'s canvas/type-scale rules here instead of reading that skill at Step 5.
