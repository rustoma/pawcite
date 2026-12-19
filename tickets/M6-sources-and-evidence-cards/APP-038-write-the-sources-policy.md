---
id: APP-038
title: Write the sources policy
milestone: APP-M6 · Sources and evidence cards
labels: learning, data
size: S (about 1 h)
depends_on: APP-037
---

# APP-038 · Write the sources policy

## Goal
`docs/sources-policy.md` says, for each kind of source, what PawCite may store and what it may
show, so every later data ticket can follow it.

## Why it matters
A paid paper, an open-access paper, a veterinary website and a Polish law each come with different
rules. Deciding once, in writing, stops the project from storing something it should not.

## You will learn
Polish copyright basics in plain words. This is not legal advice.
- Copyright protects the **wording**, not the facts: findings, numbers and methods are free
  (art. 1 ust. 2¹).
- A reworked version **or a translation** of someone's text is a derivative work and needs their
  permission (art. 2). Writing a paper's sentences in Polish does not make them yours.
- Personal use is broader than public use (art. 23). Short quotes with attribution are allowed
  for explanation or critique (art. 29).
- Laws and official documents are not protected at all (art. 4), which matters for the Polish
  dog-law features later.
- Text and data mining is allowed unless the rights holder has opted out (art. 26³).
- Licences: CC BY (reuse with credit), CC BY-NC (no commercial use), CC BY-ND (no derivatives),
  and "all rights reserved".
- What you bought is also a contract: purchase terms can forbid AI use, whatever copyright says.

## Steps
1. Create `docs/sources-policy.md` with a table: source type, what we store, what we show, notes.
   - **Open access, CC BY or CC0**: full text and chunks; show short excerpts with credit and
     the licence.
   - **Open access, CC BY-NC or CC BY-ND**: full text for search while PawCite is personal;
     flagged `restricted` for review before it goes public.
   - **Paid or subscription papers**: an evidence card only (facts in your own words, DOI, link,
     at most one short quote). No PDF in the repo, the database or the index. Never send the
     full text to a model unless the purchase terms allow it.
   - **Abstracts**: from open-access records; otherwise only a link.
   - **Veterinary websites** (the food list): short facts in your own words and a link.
   - **Polish laws and official documents** (for example the acts on chipping and registration,
     or on keeping dogs on chains): free to store in full; always link the official source.
2. Add a "Before going public" checklist: review `restricted` items, check the purchase terms of
   every paid paper, and talk to a Polish IP lawyer.
3. Link the policy from `README.md`, and add a line to `AGENTS.md`: "Data tickets follow
   `docs/sources-policy.md`."

## Acceptance criteria
- [ ] The policy covers the six source types above, each with store and show rules.
- [ ] `AGENTS.md` tells AI assistants to follow it.

## Explain it back
1. Why can PawCite store "a 2023 study of 200 dogs found X" from a paid paper, but not a Polish
   rewrite of the paper?
2. What changes on the day PawCite has users other than you?

## Notes for the AI
Explain the legal ideas simply and say you are not a lawyer; do not present the policy as legal
advice. Keep the policy short: a checklist and a table, not an essay.
