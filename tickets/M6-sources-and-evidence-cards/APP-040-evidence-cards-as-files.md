---
id: APP-040
title: Evidence cards as files
milestone: APP-M6 · Sources and evidence cards
labels: python, data, testing
size: S (about 1 h)
depends_on: APP-039
---

# APP-040 · Evidence cards as files

## Goal
Cards live as TOML files in `data/evidence-cards/`, a command checks all of them, and CI fails if
any card is invalid.

## Why it matters
Each card arrives through a reviewed pull request, so you have a history of what you stored, when
and why. Later, in the Papers in milestone, a job loads the cards into the database.

## You will learn
- `pathlib.Path.glob` (like `fast-glob`) and loading TOML into a model with
  `EvidenceCard.model_validate(tomllib.load(file))`.
- A small command-line tool with `argparse` (like `commander`), run with `python -m`.
- Collecting the errors from every file before failing, instead of stopping at the first.

## Steps
1. Create `data/evidence-cards/` at the repo root with:
   - `README.md`: how to write a card, with a link to the policy;
   - `_template.toml`: every field, with a short comment on each.
2. File names come from the DOI, with `/` replaced by `_` (for example `10.3390_ani1203.toml`).
   Files starting with `_` are skipped.
3. `load_cards(folder) -> list[EvidenceCard]` raises one error that lists every bad file and the
   field that failed. It also checks that each file name matches the card's DOI.
4. `uv run python -m pawcite_core.cards check ../data/evidence-cards` prints "N cards OK" or the
   problems.
5. A test that loads the real folder, so CI checks every card. It passes with zero cards.
6. Test fixtures: one valid card and two broken ones, in `core/tests/fixtures/cards/`.

## Acceptance criteria
- [ ] The check command reports every bad file, with the field that failed.
- [ ] CI fails if any card in `data/evidence-cards/` is invalid.

## Explain it back
1. Why collect all the errors before failing?
2. Why keep cards as files in git rather than only in the database?
