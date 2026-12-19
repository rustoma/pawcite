---
id: APP-042
title: Write your first evidence cards
milestone: APP-M6 · Sources and evidence cards
labels: data, hands-on, learning
size: M (about 2 h)
depends_on: APP-041
---

# APP-042 · Write your first evidence cards

## Goal
You read two papers, one open-access and one you paid for, and write an evidence card for each,
following the policy.

## Why it matters
This is the skill the whole app rests on: turning a study into a short, honest summary that is
yours to store.

## You will learn
- Reading a paper for what matters: the question, the design, the dogs, the results and the
  limitations.
- Judging how strong the evidence is.
- Writing facts in your own words, in Polish, without translating the authors' sentences.

## Steps
1. Choose an open-access paper under CC BY (for example from MDPI *Animals*, *Frontiers in
   Veterinary Science* or *PLOS ONE*) and a paid paper you own. Keep the paid PDF in `library/`.
2. Read each one and make notes. Then close the paper and fill in `_template.toml` from your
   notes, in Polish. Finally, check the numbers against the paper.
3. For the paid paper: at most one quote of up to 25 words, with its page; no copied figures or
   tables.
4. Run `uv run python -m pawcite_core.cards check ../data/evidence-cards`.
5. Ask the AI to review both cards against `docs/sources-policy.md`.

## Acceptance criteria
- [ ] Two valid cards, one `open` and one `paid`, merged through a pull request.
- [ ] No sentence in either card is a translation of a sentence in the paper (you checked).
- [ ] The AI review found no policy problems, or you fixed them.

## Explain it back
1. How did you choose the evidence level for each paper?
2. Which parts of the paid paper did you leave out on purpose, and why?

## Notes for the AI
Hands-on: the human reads and writes. Review the cards only against the policy and the model's
limits. Never ask the human to paste the paid paper's text or upload its PDF; if a fact needs
checking, ask them to check it in the paper.
