---
id: APP-030
title: Ask checks the food list first
milestone: APP-M5 · Answers you can see
labels: python, api, testing
size: S (about 1 h)
depends_on: APP-029
---

# APP-030 · /ask checks the food list first

## Goal
When a question is about a food on the list, the verdict comes from the list, toxic foods always
open with a vet alert, and the model only adds a short explanation.

## Why it matters
This is where "facts from a checked list, words from the model" becomes real behaviour.

## You will learn
- Ordering checks from fixed rules to the model (like checking a cache before a network call).
- Giving the model trusted facts as context, so it explains the same verdict instead of
  inventing its own.
- Testing a model that disobeys.

## Steps
1. In `answer_in_blocks`, call `find_food(question)` first.
2. If a food is found:
   - for `toxic`, start with a `VetAlertBlock`: "Jeśli pies już to zjadł, od razu skontaktuj się z weterynarzem.";
   - then the entry's `VerdictBlock`;
   - then the model's blocks. Pass the entry to the model as context, tell it not to give its own
     verdict, and remove any `verdict` block it returns anyway.
3. If no food is found, use the normal path from APP-028.
4. Tests: chocolate gives `[vet_alert, verdict(toxic), ...]`; carrots give `[verdict(safe), ...]`;
   a fake model that returns its own verdict has it removed; an unknown food uses the model path.
5. Try it on your phone.

## Acceptance criteria
- [ ] Food questions on the list never show a verdict made by the model.
- [ ] Toxic foods always start with a vet alert.
- [ ] Tests cover toxic, safe, unknown, and a model that disobeys.

## Explain it back
1. What happens if the model returns its own verdict anyway, and why test for it?
2. Why does the vet alert come before the verdict?
