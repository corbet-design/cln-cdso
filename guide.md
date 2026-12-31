# How to describe outlines

## 1. What `cdso` decides, and its border

An outline in `cdso` is a **proven, reusable structure** for a work: its structural character, what the work aims to do, how its argument moves, and its parts in order with each part's role, mode, budget and handoff. It serves `cgso` (the shared outline engine) and generators that build multi-part works (`cgsa`, `cgsb`, `cgsd`, `cgsf`, `cgsk`, `cgsl`, `cgsp`, `cgsr`, `cgsu`).

Its border with neighbours:
- **Stories (`cdss`)** hold what is told (characters, conflict, turning points). One story can fit several outlines; one outline carries many stories.
- **Journeys (`cdsj`)** map a person's path across interfaces and touchpoints (`ordering`, `exits`). An outline structures one work.
- **Keynotes (`cdsk`)** coordinate a live performance on a timeline (`cast`, `speaker-place`, `framing`, `visual-channel`, `advance`).
- **Decks (`cdsd`), pages (`cdsp`) and web (`cdsw`)** own visual layout (`cdsd` also owns slide `delivery`, single-slide density and `max-text-run`). Consecutive same-mode limits in non-deck outlines belong in `never` or `words.md`.
- **Tone (`cdst`)** owns wording, `grammatical-voice` and address.
- **Generators (`cgso`)** plan one specific production with real topics, briefs, generator orders and estimated cost.

## 2. Where recognition lives, and the five fields to start with

Two outlines can share the same `aim`, `progression`, part count and `size`, yet a reader recognises them at once by the same features a good parodist or genre analyst isolates: the opening gambit, *where the payoff lands* (front-loaded `answer-first` vs. withheld reveal), the proportion between setup and proof (`share`), and the hallmark turn recorded in `signature`.

Start with `essence` (`character`, `signature`, `never`) — enough on its own for a usable entry — then add the five `structure` fields (`aim`, `progression`, `flow` on the whole; `role`, `mode` on each `[[part]]` with `id` and `about`). Add `budget` (`unit`, `size`, `part-size`, `share`, `level`) and `connections` (`transition`, `presence`) when lengths, nesting or repeating slots matter: `part-size` sets the absolute budget per instance, and `share` sets the pooled percentage (`optional`/`zero-or-more` slots use `0` lower bound so active spine ranges span 100%). Omit `level` on flat outlines (`1` by default); in linear outlines, `level = 2+` sub-parts subdivide their parent's `share` (leave slack if the parent carries its own lead-in), whereas under `flow = "branching"`, `level = 2+` children form off-spine drill-downs budgeted outside the main spine (`share = [0, 0]`). Omit `progression` (or use `topical`) on `random-access` outlines, and omit `transition` on the final part, at branch ends, and in `random-access` outlines. Use `transition` for an inline handoff, and a standalone `[[part]]` (`role = "transition"` or `mode = "break"`) when a divider takes its own budgeted slot.

## 3. How to describe one well

- **State what to do, not only what to avoid:** Anthropic and DAIR.AI note that positive rules work better than bare negative prohibitions ("do not..."). Pair each `never` item with its positive replacement in `words.md` and state *why* it matters.
- **Be specific, structured, and non-contradictory:** OpenAI, Anthropic and Google all stress clear instructions, explicit structure/delimiters, and concrete examples. Keep `size`, `part-size`, `role` and `words.md` aligned so constraints do not conflict, and steer cadence with `examples/`.
- **Lock the skeleton before drafting:** outline-first pipelines (STORM, PPTAgent) establish the hierarchical outline and part roles before body generation.
- **What `words.md` does better than fields:** explain *why* parts sit in this order, what stays out of a part so roles do not blur, how continuity carries across parts, and translation headroom where other languages run longer.
- **What `examples/` does better than both:** show how proportions and turns actually feel — an annotated slide map, script beat sheet or rundown. Pick a finished work whose structure held up; list in `shows` only the fields demonstrated (`like = false` for structural anti-patterns), and say in `note` which move to watch and what to ignore (topic, prose style, visual polish).

## 4. Sublevels and shared entries

- **Sublevels (`entries/<name>/<sublevel>/`)** override non-identity whole-outline fields (`size`, `unit`, `flow`). When parts use `share` percentages, rescaling `size` in a sublevel works without rewriting every part; overriding any per-part field requires redeclaring `[[part]]` with `id` and `about`. Setting `never` (or any field) in a sublevel replaces the base value rather than appending; add extra constraints in `words.md`.
- **Shared entries (`shared/<name>/`)** hold non-identity whole-outline modifiers combined via `+` (`ada + short-cut`): e.g. tightening `size` or switching `flow = "branching"`. Because shared fields replace inherited values, write additive constraints in `words.md` rather than `never`.

## 5. Mixing

When blending two or three outlines (`from` in `entry.toml`), treat the mix as a fresh structural design in `cdse` rather than an arithmetic average:

- **What can lie in between:** `size`, `part-size`, `share` (re-normalised so parts sum cleanly to 100%), `level` depth, and `character` adjectives weighted toward the dominant donor.
- **What must be taken whole from one:** `aim`, `unit`, `flow`, macro `progression` (or clearly split: one donor supplies macro `progression`, another supplies nested `level = 2` sub-parts), and each kept `[[part]]` (`id`, `about`, `role`, `mode`, `presence`) — half a `hook` or half a `counterpoint` is nothing.
- **What goes wrong:** grafting an `answer-first` opening onto a delayed-reveal middle spoils the payoff; pasting two donors' parts together bloats `size` and breaks `share` totals; leaving conflicting `transition` styles creates cadence whiplash.
- **How `character`, `signature`, `never` form:** choose the 2–4 `character` adjectives of the resulting shape, merge `never` invariants (dropping only what conflicts with the intended blend), and write a **new `signature`** naming the structural move that distinguishes the mix itself.
- **How one adjective shifts fields:** `"warmer"` moves `progression` away from blunt `answer-first` toward `problem-solution` or `motivated`, widens `hook`/`context` `share` (toward 12–15%), swaps `direct` `transition`s for `preview`/`recap`, and favours `dialogue` or concrete `proof` before `action`. `"Tighter"` drops `optional`/`zero-or-more` parts, trims `size`, flattens `level`, and shifts `transition`s to `direct`/`contrast`.

## 6. Together with others

| Category | Must agree | May contrast on purpose |
|---|---|---|
| `cdss` stories | Turning points fit the outline's `role` slots and `progression` | `cdss` `chronology = "in-medias-res"` inside a `problem-solution` outline |
| `cdst` tone | `transition` cues and `aim` match tone's `directness` and address | Warm conversational tone inside a strict `imrad` or `answer-first` outline |
| `cdsd` decks | Outline `unit = "slides"`, `size` and `mode` align with `cdsd` `delivery` and slide kinds | Sparse visual slides carrying a dense multi-level outline |
| `cdsp` pages | Outline `level` depth maps cleanly onto `cdsp` `heading-placement` and `section-start` | Classical print grid carrying a fast `answer-first` outline |
| `cdsk` keynotes | Live beats follow the outline's `role` order and `share` proportions | Theatrical pauses (`pre-wait`) stretching a tight outline slot |
| `cdsb` brand | Outline `never` and `aim` respect brand `never` invariants and character | — |
| `cdsj` journeys | Outline `aim` serves the journey step `goal` when structuring a step's walkthrough or guide | Internal `progression` inside one step's work |

## 7. Sample (invented)

Keep `entries/` and `shared/` for the project owner's real names. Shown below is an invented `entry.toml` named `sample`:

```toml
contract = 1
about = "Invented sample: short problem-solution product showcase."
state = "draft"

[fields]
character = ["brisk", "problem-first", "visual-led"]
signature = "Opens on five seconds of unassisted friction before any word of solution."
never = ["greet the viewer", "stack two speech parts without a visual or demo"]
aim = "showcase"
progression = "problem-solution"
flow = "linear"
unit = "seconds"
size = [55, 65]

[[part]]
id = "hook"
about = "Show the broken workflow in one concrete moment."
[part.fields]
role = "hook"
mode = "visual"
part-size = [5, 7]
share = [8, 12]
transition = "contrast"
presence = "required"

[[part]]
id = "demo"
about = "Walk through the working replacement end to end."
[part.fields]
role = "solution"
mode = "demo"
part-size = [40, 46]
share = [68, 76]
transition = "signpost"
presence = "required"

[[part]]
id = "close"
about = "State the outcome and where to try it."
[part.fields]
role = "action"
mode = "speech"
part-size = [10, 12]
share = [15, 20]
presence = "required"
```

## 8. This form follows ...

This form adopts existing open standards, discourse schemas, outliner formats, and generation frameworks rather than inventing private terms:

| Adopted scheme | What is taken | Where it departs and why |
|---|---|---|
| [W3C EPUB SSV 1.1](https://www.w3.org/TR/epub-ssv-11/), [RST](https://www.sfu.ca/rst/01intro/definitions.html), [PPTAgent](https://github.com/icip-cas/PPTAgent) | Functional part `role`s (`summary`, `context`, `proof`, `counterpoint`, `reference`) | Collapses RST's 32 academic relations and EPUB's print divisions into 12 plain-English roles |
| [OPML 2.0](https://opml.org/spec2.opml), [OASIS DITA 1.3 `<map>`](https://docs.oasis-open.org/dita/dita/v1.3/os/part2-tech-content/langRef/base/map.html), [STORM](https://github.com/stanford-oval/storm), [Org Headlines](https://orgmode.org/manual/Headlines.html), [Typst Outline](https://typst.app/docs/reference/model/outline/) | Tree `level`s, ordered vs. unordered `flow` (`sequence` vs. `family`), outline-first drafting | Flat `[[part]]` + `level` because `LAYOUT.md` forbids nested `[[part]]` arrays; plain `flow` instead of DITA `sequence`/`family` tags |
| [reveal.js](https://revealjs.com/markup/), [Slidev](https://sli.dev/guide/syntax), [Diátaxis](https://diataxis.fr/map/) | Two-axis `branching` `flow`, non-linear `random-access`, separated user `aim`s | Omits CSS themes, component layouts, and site navigation (`cdsd`, `cdsw`, `cdsj`) |
| [Schema.org `HowTo`](https://schema.org/HowTo), [Org Effort](https://orgmode.org/manual/Effort-Estimates.html), [Bike](https://www.hogbaysoftware.com/bike/) | Duration/word budgets (`unit`, `size`, `part-size`) | Drops `supply`, `tool`, `estimatedCost` and `TODO` workflow states (per-work spend lives in `cgso`) |
| [RELAX NG](https://relaxng.org/tutorial-20011203.html) | Slot cardinality (`required`, `optional`, `one-or-more`, `zero-or-more` in `presence`) | Drops XML syntax |
| [Public Speaking Project 8.3–8.5, 9, 13.3](https://socialsci.libretexts.org/Bookshelves/Communication/Public_Speaking/Public_Speaking_(The_Public_Speaking_Project)/08%3A_Organizing_and_Outlining/8.03%3A_Organizational_Styles), [NN/g](https://www.nngroup.com/articles/inverted-pyramid/), [BLUF](https://en.wikipedia.org/wiki/BLUF_(communication)), [IMRAD](https://en.wikipedia.org/wiki/IMRAD) | `progression` patterns (`answer-first` vs. delayed payoff, `imrad`), `transition` cues, `share`, `mode`s | Drops speech topic, thesis, and stage posture (`cgso` / `cdsk`) |
| [Genre studies](https://en.wikipedia.org/wiki/Genre_studies), [Parody](https://en.wikipedia.org/wiki/Parody) | Staged goal-oriented structure and recognizable conventions (`signature`, `aim`, `role`) | Adopts `LAYOUT.md` `essence` (`character`, `signature`, `never`) across all categories |
| [Gamma API](https://developers.gamma.app/guides/generate-api-parameters-explained) and prompting guides ([Anthropic](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/claude-prompting-best-practices), [OpenAI](https://developers.openai.com/api/docs/guides/prompt-engineering), [Gemini](https://aistudio.google.com/docs/prompting-strategies), [DAIR.AI](https://www.promptingguide.ai/introduction/tips)) | Purpose, explicit structure, length budgets, positive framing, examples | Leaves single-work `audience` (order / `cdss.audience` / `cdsj.actor`), `textMode`/`cardSplit` (`cgso`), and model syntax (`cai`) out of `cdso` |
