---
name: template-from-reference
description: Analyze a reference slide deck (images, a PDF, or an existing open-slide `slides/<id>/index.tsx`) and extract it into a reusable structural + linguistic template — page-by-page purpose, the deck's narrative arc, and per-text-block sentence pattern / word choice / style / tone / tense. Use this whenever the user wants to reverse-engineer a presentation's structure, "萃取投影片模板", "分析這份投影片的架構", build a template from an existing deck, or match the voice of a reference deck before authoring a new one. This is the first step before `build-slide-grill-me` — always run it when a reference deck exists, even if the user's real goal is just "make a deck like this one."
---

# Extract a template from a reference deck

This skill turns a reference presentation into a **portable spec**: not the reference deck's exact words, but the *shape* those words take — so a later deck on a different topic can be authored in the same voice and structure. Read `../DESIGN_FOUNDATIONS.md` before starting if you haven't already; it explains why this skill mirrors open-slide's native `create-theme` (paired-file, fixed-section pattern) and `slide-authoring` (reference-file splitting).

You only write `templates/<id>.md` (and, if it grows past ~400 lines, split into `templates/<id>/` + `references/*.md` the same way `slide-authoring` does). Never touch `slides/`, `themes/`, `package.json`, or other config.

## The core discipline: extract, don't invent

Every pattern you claim — a sentence structure, a tone, a tense convention — must be traceable to something actually in the reference. If you can't point to the page and block it came from, you're inventing, not extracting. When a pattern only shows up once and you're not sure it's a convention or a one-off, say so in the template rather than presenting it as a hard rule.

## Step 1 — Get the reference into view

- **Images** (screenshots, exported slide PNGs/JPGs): read each with the `Read` tool — it accepts images directly. Read them in deck order.
- **PDF**: use the `pdf` skill first to extract pages/text, then treat each page like an image/text pair.
- **Existing open-slide slide**: read `slides/<id>/index.tsx` directly. Each exported `Page` component in the array is one page, in order — no need to guess sequence.
- If the user hasn't said which of these it is, ask once, plainly ("do you have images, a PDF, or is this an existing slide in this project?") rather than guessing.

## Step 2 — Page-by-page purpose (一頁在講什麼)

Before analyzing language, go through the deck front to back and write one line per page: what is this page *for*? Not what it says — what job it's doing in the deck. Examples: "establishes the problem's cost in dollars", "introduces the three-option comparison", "asks for a specific decision by a specific date".

Keep this as a working list — you'll use it in Step 3 to find the arc and in Step 4 to group pages into roles.

## Step 3 — Find the story line (故事線)

Read the Step 2 list top to bottom as a sequence of beats, not a table of contents. A business deck's page order is rarely arbitrary — it's usually walking the reader through an argument: problem → evidence → options → recommendation → ask, or context → insight → implication → next steps, or some deck-specific variant.

Name the beats explicitly, in order, as short labels (e.g. "Situation → Complication → Options → Recommendation → Next steps"). If a page doesn't obviously belong to a beat, that's worth noting — either it's a transition/divider page, or the arc has a beat you haven't named yet.

This becomes the **Story arc** section of the output.

## Step 4 — Group pages into roles, not page numbers

A 12-page deck rarely has 12 distinct page designs — it usually repeats a handful of roles (e.g. Cover, Section divider, Data insight, Comparison, Recommendation, Closing). Group your Step 2 list by role. The template you produce documents **one entry per role**, not per literal page — that's the difference between a template and a transcript.

If two pages look similar but serve different beats in the story arc (e.g. two "Data insight" pages, one showing the problem's scale and one showing the solution's impact), they can still share one role template — the *role* is what's reusable, the specific numbers are what changes per use.

## Step 5 — Per-block linguistic extraction

For each page role, look at its blocks — typically **title**, **body**, and optionally a **visual** (chart/icon/image). For every text block, extract:

- **Template** — the fill-in-the-blank shape. E.g. a title block might reduce to `[Metric] [verb: grew/fell/reached] [magnitude] [timeframe]`.
- **Narrative structure** — what order the block's own sub-parts appear in (e.g. "claim, then supporting number, then so-what").
- **Sentence pattern** — length and grammatical shape: is it a full sentence, a sentence fragment, a noun phrase, a bullet list of parallel short clauses? Subject-verb-object with a number, or a label-first constructions?
- **Word choice (用字)** — register (formal/casual), jargon density, concrete vs. abstract vocabulary, whether numbers are always present.
- **Style** — is it a single flowing paragraph, a bulleted list, one big number with a caption, a callout?
- **Tone (語氣)** — assertive/declarative, consultative/hedged, neutral-analytical, urgent, celebratory. Look for actual word choices that signal this (hedging words like "可能/或許" vs. flat declaratives).
- **Tense (時態)** — present tense stating facts, past tense reporting results, future/conditional proposing action. Note if this shifts predictably by role (e.g. "current state" pages are present tense, "recommendation" pages are future/imperative).

Do this analysis per role, not per literal page — but always anchor it with **one real, quoted-or-closely-paraphrased example lifted from the actual reference**, not an invented one. This is the evidence that the extraction is faithful.

## Step 6 — Read what the visuals are saying

You don't need to reproduce or describe images pixel-for-pixel. What matters is **communicative function**: is this chart proving a number the text just claimed? Is this icon just decorative? Is this a process diagram carrying information the text doesn't repeat? Is it a photo establishing credibility/context rather than data?

Note this per role as "visual role" — even a role with no visual should say so explicitly ("text-only; no visual accompanies this role"), so the later authoring skill knows not to invent one.

## Step 7 — Write `templates/<id>.md`

Pick a kebab-case id describing the deck's genre or source (e.g. `board-update-quarterly`, `sales-pitch-enterprise`). Check `templates/` for collisions before writing.

Use this exact section order — content adapts, headings stay fixed (mirrors `create-theme`'s convention):

```markdown
---
name: <Human title>
description: <one-line pitch — what kind of deck this template produces>
source: <what was analyzed — file paths, or "12-page PDF: Q3 board update">
---

# <Template name>

## Story arc

1. **<Beat name>** — <one line: what this beat accomplishes>
2. **<Beat name>** — …
   (continue for every beat found in Step 3)

## Page templates

### <Role name> (e.g. "Cover")

**Purpose**: <one line>

**Blocks present**: title (required/optional) · body (required/optional) · visual (required/optional/none)

**Title**
- Template: `<fill-in-the-blank shape>`
- Sentence pattern: <description>
- Word choice: <description>
- Style: <description>
- Tone: <description>
- Tense: <description>
- Example from source: "<real example>"

**Body** (same sub-fields as Title, or state "not present in this role")

**Visual role**: <what the chart/icon/image is doing communicatively, or "none">

(repeat this subsection for every distinct role found in Step 4)

## Language guide (deck-wide)

- Overall register: <formal/casual, and how consistent it is across roles>
- Tense conventions: <does tense shift predictably by role/beat?>
- Terminology conventions: <recurring terms, abbreviations, how numbers are formatted>
- Sentence-length ceiling: <the tightest constraint observed — e.g. "no bullet exceeds ~12 words">

## Self-review checklist

- [ ] Every page in the source was assigned to a role in Step 4 — none skipped.
- [ ] Every role template's Title/Body sub-fields are backed by a real example from the source, not invented.
- [ ] Story arc beats are stated as an ordered list, and every role maps to at least one beat (or is explicitly noted as a transition/divider).
- [ ] Visual role is documented for every role, including roles with no visual.
- [ ] Language guide captures cross-role constants, not a repeat of any single role's specifics.

## Anti-patterns

- ❌ One template subsection per literal page number instead of per role — this turns the template into a transcript, not a reusable spec.
- ❌ Claiming a sentence pattern or tone without a real example from the source to back it.
- ❌ Inventing content, numbers, or wording not present in the reference "to fill out the example."
- ❌ Skipping the visual-role analysis because the image wasn't literally extracted — the *function* still needs to be named.
- ❌ Treating a one-off phrasing (seen once, in one page) as a deck-wide convention without flagging the uncertainty.
```

## Step 8 — Self-review

Run the checklist embedded in the template above before handing off — verify it against what you actually read, not from memory.

## Step 9 — Hand off

Tell the user:

- The template id and file path (`templates/<id>.md`).
- A one-line summary of the story arc found.
- How many distinct page roles were extracted, out of how many literal pages in the source.
- That `build-slide-grill-me` (the next skill in this set) will read this template when authoring a new deck in the same voice/structure.

Do not start authoring a new deck yourself — this skill's output is the spec, not the deck.
