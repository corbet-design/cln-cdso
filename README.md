# cdso: design, outlines

**The proven structures works are built from.**

| | |
|---|---|
| Category | `outline` (`o`), `shape = "parts"` |
| Belongs here | reusable structures for works — pitch decks, product demos, shorts, articles, guides, books — their essence and parts in order, with role, mode, size and connections |
| Serves | `cgso` (outlines) and generators that build multi-part works (`cgsa`, `cgsb`, `cgsd`, `cgsf`, `cgsk`, `cgsl`, `cgsp`, `cgsr`, `cgsu`) |
| Border | not what is told (`cdss`, stories); not user paths across touchpoints (`cdsj`, journeys); not stage performance timelines (`cdsk`, keynotes); not visual layout or single-slide density (`cdsd`, `cdsp`, `cdsw`); not wording (`cdst`, tone); not a single work's brief or spend plan (`cgso`) |

## Layout

| Path | Holds |
|---|---|
| [form.toml](form.toml) | what can be decided for the whole outline and each part |
| [guide.md](guide.md) | how to describe, mix and pair outlines, starter fields, sample and sources |
| [entries/](entries/README.md) | one folder per outline (`entry.toml`, `words.md`, `examples/`, and sublevel folders) |
| [shared/](shared/README.md) | whole-outline modifiers combined with any entry |

Follows the shared design layout (`cds/docs/LAYOUT.md`), concept (`cds/docs/CONCEPT.md`) and improvement loop (`cds/docs/LOOP.md`).

`cds check .` checks this repository; `cds` comes from <https://git.corbet.ch/corbet-design/cln-cds>.
