---
id: APP-039
title: The EvidenceCard model
milestone: APP-M6 · Sources and evidence cards
labels: python, data, testing
size: M (about 1.5 h)
depends_on: APP-038
---

# APP-039 · The EvidenceCard model

## Goal
An `EvidenceCard` Pydantic model describes one study in a few short fields, and its limits make
it hard to paste or rewrite a paper by accident.

## Why it matters
Cards are how PawCite uses paid papers legally, and later the same model holds the cards made
automatically for open-access papers.

## You will learn
- Field constraints with `Annotated` and `Field` (`max_length`, `ge`, `pattern`), like zod's
  `.max()` and `.regex()`.
- `@field_validator` for a rule that is not a single keyword (a word count).
- `@model_validator(mode="after")` for rules that involve two fields.
- `datetime.date` fields, written as ISO dates in TOML and JSON.
- A policy encoded as types: the limits **are** the rules from `docs/sources-policy.md`.

## Steps
1. In `core/src/pawcite_core/evidence.py`:
   - `doi` (pattern `^10\.\d{4,9}/\S+$`), `title`, `year`, `journal`, `url`
   - `access: Literal["open", "paid"]` and `licence: str | None`
   - `study_type: Literal["meta_analysis", "systematic_review", "rct", "cohort", "case_control", "cross_sectional", "case_series", "case_report", "narrative_review", "other"]`
   - `dogs: int | None` (how many dogs were studied) and `population` (at most 200 characters)
   - `question` (at most 200 characters)
   - `findings`: 1 to 5 items, each at most 300 characters
   - `limitations`: up to 5 items, each at most 200 characters
   - `evidence: Literal["strong", "moderate", "weak", "very_weak"]` and `takeaway` (at most 200)
   - `quote: Quote | None`, where `Quote` has `text` (at most 25 words) and `location` (page or
     section)
   - `language: Literal["pl", "en"]`: the language you wrote the card in
   - `written_by` and `written_on: date`
2. A model validator: an `open` card must have a `licence`.
3. In the module docstring, a short table of what each evidence level means (for example: strong
   means a systematic review or several good trials; very weak means case reports or opinion).
4. Tests: a valid card; a 26-word quote fails; a 301-character finding fails; an `open` card
   without a licence fails; a bad DOI fails.

## Acceptance criteria
- [ ] All tests pass and `mypy --strict` is happy.
- [ ] Each limit has a comment pointing to the rule in `docs/sources-policy.md`.

## Explain it back
1. Why are the length limits part of the legal policy and not just tidiness?
2. When do you use `field_validator`, and when `model_validator`?

## Notes for the AI
The limits are deliberate. If a card does not fit, the answer is to write less, not to raise the
limit.
