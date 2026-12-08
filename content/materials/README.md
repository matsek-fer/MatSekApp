# MatSek Materials

A curated map of mathematics for MatSek members: what topics exist, why they are
worth your time, where to learn them, and what we plan to produce ourselves.

This directory is the single source of truth for the **Materials** page in the
app. Every topic is one Markdown file with YAML frontmatter, so the UI can parse
it without a database.

## Layout

```
content/materials/
  README.md                       # this file: schema + master topic list
  general.md                      # atlases & channels referenced from many topics
  01-classical/<topic>.md         # introductions to classical fields
  02-language/<topic>.md          # categories and the like: category theory, type theory
  03-advanced/<topic>.md          # advanced / specialized / cross-field
  connections/<a>--<b>.md         # how two topics interconnect (the connections map)
```

## Topic file schema

```markdown
---
id: analysis                      # unique slug, used in URLs and in `prerequisites`
title: Analysis
category: classical               # classical | language | advanced
tagline: one sentence shown on the topic card
prerequisites: [proofs-logic]     # ids of other topics (may be empty)
status: draft                     # draft | reviewed
ai_generated: [pitch, pitch_problems, matsek_materials]
                                  # sections still AI-drafted; remove an entry
                                  # once a member has rewritten/signed it off.
                                  # The UI renders these with a translucent band.
---

## Pitch
> _AI-generated draft — not yet reviewed by a MatSek member._   ← while flagged

A few paragraphs. Goal: make a reader who has never heard of the topic want it.

## Pitch problems
Three problems a newcomer can *understand* and start attacking. Rules:
- No vocabulary from the field itself (no "type", "functor", "measure") —
  only school mathematics and everyday language.
- Genuine problems, olympiad-flavoured where possible, not restated
  definitions or famous open problems nobody will solve.
- At least one should be attackable with pen and paper (or scissors) before
  knowing any theory.
- State the problem briefly and never include the solution route in the
  statement. Put graded hints in collapsible blocks after each problem:
  `<details><summary>Hint 1</summary> … </details>`, first hint pointing the
  direction only, later hints more specific.

## Prerequisites
Prose version of the frontmatter list + what exactly is needed from each.

## From the general materials
Every entry of `general.md` that covers this topic, with the relevant part
named (e.g. "Napkin — Part on …", "3Blue1Brown — Essence of …"). If the
Napkin has no part on the topic, say so.

## Materials
Keep it short: a handful of core items. Where a core item is paid, name a
free alternative. Optional subsections (`## Problem books`, `## Lectures`)
may follow; every entry uses the same fields.

### <Material name>
- **Link:** <url, or /path to a file under public/materials/<topic>/>
- **Type:** book | notes | video | course | paper | blog | repo | site | problems
- **Difficulty:** 1 | 2 | 3 | 4 | 5 | or a range like 2-3 / 1-5
- **Free:** yes | no | partial
- **Strengths:** ...
- **Weaknesses:** ...

## Matsek materials
Materials produced by MatSek members (scripts, problem sheets, session plans),
with links once they exist. Until then the section holds AI-generated TODO
recommendations, marked by the blockquote note. Once real items arrive,
drop `matsek_materials` from the flag and keep a visible note over the
remaining suggestions only (see `topology`); word it so it does not start
with `_AI-generated`, which is the note the loader hides.
```

## Connection file schema

One file per edge of the connections map, named `<a>--<b>.md` with the two
topic ids in alphabetical order. Unlike prerequisites, a connection is
undirected: it describes what the two fields trade with each other.

```markdown
---
between: [linear-algebra, probability]   # two topic ids, alphabetical
tagline: one sentence (≤ 25 words) saying what the two fields trade
strength: 3                              # 1 touching · 2 regular traffic · 3 inseparable
status: draft                            # draft | reviewed
ai_generated: true                       # drop once a member has signed it off
---

About 400 words (360–440 of prose). Open with the one idea that binds the
two fields, then what each gives the other, then one concrete bridge — a
named theorem or construction with an example a strong first-year student
can follow — and where to see it, naming materials already listed on the
two topic pages. Topic ids in backticks become links. Mathematics in
Unicode, as in the topic files (no LaTeX).

A diagram is optional and only where prose would be worse: a GFM table as
a dictionary between the two fields, or an inline SVG — `viewBox` set,
`width="100%"`, `style="max-width:560px"`, `role="img"` with an
`aria-label`, shapes `fill="none" stroke="currentColor"`, text
`fill="currentColor"` at 12px or larger, no other colours, well-formed
(every tag closed), at most ~40 lines, a blank line before and after.
```

## Difficulty scale

| Level | Who it is for |
|---|---|
| 1 | Curious high-schooler / anyone; no proofs assumed |
| 2 | First-year undergraduate; comfortable with proofs, learning the field |
| 3 | Upper undergraduate; standard rigorous course level |
| 4 | Graduate / research-adjacent; assumes the standard course |
| 5 | Research level; papers, monographs, frontier topics |

A material can span levels (e.g. `2-4`) when it grows with the reader.

## Categories

### 01 · Introductions into classical fields of mathematics
Analysis · Linear algebra · Combinatorics · Probability (with measure) ·
Dynamical systems & differential equations · Introduction to algebra (groups,
rings, fields) · Formal systems, set theory, logic · Metric spaces & topology ·
Computer science (DSA, distributed systems, applied math, complexity theory)

### 02 · Categories and the like
Category theory & type theory: what makes them powerful; compositionality;
categorification of classical subjects; applied category theory; category
theory applied to every field in 01 from a higher vantage point; higher
category theory; comparison with natural language and complexity of language.

### 03 · Advanced / specialized
Advanced topics in every field of 01; connecting fields; applications in
physics (Noether, topological groups, Lie algebras, gauge theory); advanced
logic (Gödel, Löb); functional analysis; geometry (Erlangen program,
categorification of geometry); CS (computability, open-source game theory,
compositional game theory, geometric & categorical deep learning); modelling
and categorification of physics.

## Master topic list

Status: ☐ not started · ◐ draft · ● reviewed

### general
- ◐ `general` — General materials (atlases, indices, YouTube channels)

### 01-classical
- ◐ `real-analysis` — Real analysis
- ◐ `complex-analysis` — Complex analysis
- ◐ `linear-algebra` — Linear algebra
- ◐ `combinatorics` — Combinatorics
- ◐ `probability` — Probability (with measure)
- ◐ `dynamical-systems` — Dynamical systems & differential equations
- ◐ `algebra-intro` — Introduction to algebra (groups, rings, fields) (problem sheet hosted: free groups, presentations, free products)
- ◐ `logic-sets` — Formal systems, set theory, logic
- ◐ `topology` — Metric spaces & topology (script hosted: lectures 1–5)
- ◐ `cs-foundations` — CS: DSA, distributed systems, applied math, complexity

### 02-language
- ◐ `category-theory-intro` — Category theory: motivation and first concepts
- ◐ `type-theory` — Type theory & the Curry–Howard–Lambek correspondence
- ◐ `compositionality` — Compositionality & what makes the language powerful
- ◐ `applied-category-theory` — Applied category theory
- ◐ `categorical-classical` — Categorification of classical fields
- ◐ `higher-category-theory` — Higher category theory

### 03-advanced
- ◐ `advanced-analysis` — Advanced analysis & functional analysis
- ◐ `galois-theory` — Galois theory (notes hosted: Chebotarev's density theorem)
- ◐ `representation-theory` — Representation theory
- ◐ `commutative-homological-algebra` — Commutative & homological algebra
- ◐ `physics-symmetry` — Noether, topological groups, Lie algebras, gauge theory
- ◐ `advanced-logic` — Gödel, Löb, provability, reverse mathematics
- ◐ `geometry` — Erlangen program, categorification of geometry
- ◐ `computability` — Computability & complexity, advanced
- ◐ `open-source-game-theory` — Open-source game theory
- ◐ `compositional-game-theory` — Compositional game theory

### Potential lecture topics (no materials page)
- Geometric & categorical deep learning
- Modelling & categorification of physics
- Bridges between fields

### Deferred
- `language-and-complexity` — Natural vs formal language, complexity of
  language (removed for now; last draft is in git history, commit
  "Add language and complexity topic").

## Maintenance notes

- Links were collected without live verification from the authoring
  environment. Run a link check before the page ships.
- Prefer free, legally available sources; mark paid books honestly.
- Lists are deliberately short. Breadth lives in `general.md` (Real Not
  Complex, the Napkin, the Princeton Companion), not in topic files.
- Strengths/weaknesses are opinions — sign heavy edits in the git log.
- Hosted files live under `public/materials/<topic>/` and are linked
  root-relative (`/materials/topology/predavanje-1.pdf`); the loader treats
  such a Link as a real link, and the middleware already serves everything
  under `/materials` without a session.
- A hosted file is a PDF or one self-contained `.html` page (the lecture
  notes on `algebra-intro` and `galois-theory`). Such a page is served as
  it is, outside the site's layout, so it carries its own styles; those two
  fetch only their fonts and MathJax from a CDN. The renderer opens both
  kinds in a new tab. Say in the entry when a hosted page was AI-drafted:
  with `matsek_materials` dropped, nothing else marks it.

## TODO

- UI (done): `/materials` renders this directory; sections listed in
  `ai_generated` get a translucent band, `<details>` hints collapse, and
  `topic-id` code spans link to topics. Loader: `src/lib/materials.ts`.
  The page chrome is bilingual (`src/lib/i18n/materials.ts`); the topic
  files themselves are English and shown as they are in both languages.
- `compositionality`: pitch problems still not final (several attempts);
  revisit with a member who knows the field. Its Braess problem now also
  appears in `compositional-game-theory` (its natural home) — replace one.
- `topology`: lectures 6 onwards of the script, when they arrive — one
  PDF each under `public/materials/topology/`, one list item each.
- `connections/`: all 48 pages were AI-drafted and AI-reviewed, none read
  by a member yet. Review pass owed; drop `ai_generated` as each is signed
  off. Adding an edge is one new file; the map and the topic pages pick
  it up on the next load.
- Review pass still owed on: `galois-theory`, `representation-theory`,
  `commutative-homological-algebra`, `physics-symmetry`, `advanced-logic`,
  `geometry`, `computability`, `open-source-game-theory`,
  `compositional-game-theory` (written without review).
