---
id: APP-029
title: Can my dog eat it - a food list from veterinary sources
milestone: APP-M5 · Answers you can see
labels: python, data, testing
size: M (about 2 h)
depends_on: APP-028
---

# APP-029 · Can my dog eat it? A food list from veterinary sources

## Goal
A small food list (safe, caution, toxic) lives in the repo as a TOML file that you checked
yourself against veterinary sources. It loads into Pydantic models, finds foods in Polish and
English questions, and tests guard the safety rules.

## Why it matters
Whether chocolate is toxic must never depend on what a model happens to say. Facts that keep a
dog safe come from a checked list; the model only explains them.

## You will learn
- `tomllib`, in the standard library since Python 3.11. You already know TOML from `pyproject.toml`.
- `importlib.resources` to read a data file that ships inside the package.
- `functools.cache` to load the file once (like a module-level memo in JavaScript).
- Data as code: the list changes only through pull requests, so every change is reviewed and
  has a history.
- Polish inflection: "czekolada", "czekoladę" and "czekolady" are the same food, so matching
  needs a list of word forms.

## Steps
1. Create `core/src/pawcite_core/data/foods.toml` with 10 foods to start: chocolate, grapes and
   raisins, xylitol, onion and garlic, macadamia nuts, carrots, apples (without core and seeds),
   plain cooked chicken, cheese, and peanut butter without xylitol. Each entry has:
   - `id`, `name_pl`, `name_en`
   - `match`: word forms to look for, Polish and English (`["czekolad", "chocolate"]`; a stem
     such as `czekolad` matches every form)
   - `level`: `safe`, `caution` or `toxic`
   - `headline` and `why` in Polish, one or two sentences in your own words
   - `sources`: links to veterinary sources you opened
   - `checked_by` and `checked_on`
2. A `FoodEntry` model, `load_foods()` with `@cache`, and `find_food(question) -> FoodEntry | None`
   that lowercases with `casefold()` and checks the `match` list at the start of a word (a regex
   with `\b`). Short stems match too much: `ser` (cheese) would also match `serce` (heart), so
   list full forms for short words (`ser`, `sera`, `serem`).
3. `FoodEntry.to_block() -> VerdictBlock`.
4. Tests:
   - every entry has at least one source and a non-empty `checked_by`;
   - no `headline` or `why` contains an amount (a number followed by g, mg, kg, ml or "na kg");
   - every toxic headline starts with "Nie";
   - `find_food("Czy pies może jeść czekoladę?")`, `find_food("Can my dog eat grapes?")` and
     `find_food("rodzynki")` find the right entries; `find_food("Czy pies może jeść marchewkę?")`
     finds carrots.
5. Check every entry yourself against its sources and fill in `checked_by`.

## Acceptance criteria
- [ ] 10 entries, each checked by you against at least one veterinary source.
- [ ] Tests fail if an entry has no source, no checker, or an amount.
- [ ] Polish questions with inflected words find the right food.

## Explain it back
1. Why is this list a file in git instead of something the model knows?
2. What does `@cache` do, and when would it be the wrong choice?
3. Why does matching on a stem like `czekolad` work better than matching on "czekolada"?

## Notes for the AI
You may draft entries, but leave `checked_by = ""` so the test fails until the human has checked
each one. Never invent a source URL. Use only pages the human opens and confirms, for example a
poison-control list or a veterinary manual. No quantities or doses anywhere, and the text is in
the human's own words (see `docs/sources-policy.md` once APP-038 exists).
