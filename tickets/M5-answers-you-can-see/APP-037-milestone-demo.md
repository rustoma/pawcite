---
id: APP-037
title: Milestone demo - answers you can see
milestone: APP-M5 · Answers you can see
labels: learning, mobile
size: S (about 45 min)
depends_on: APP-036
---

# APP-037 · Milestone demo: answers you can see

## Goal
A short recording shows the food checker and the animated answers on a phone, and version 0.2.0
is tagged.

## Steps
1. Record on your phone:
   - "Czy pies może jeść winogrona?" (vet alert, toxic verdict, a buzz),
   - "Czy pies może jeść marchewkę?" (safe),
   - "Jak nauczyć psa chodzić na luźnej smyczy?" (steps),
   - "Czy pies merdający ogonem zawsze jest szczęśliwy?" (myth vs fact).
2. Repeat the first question with reduce motion on, and with VoiceOver or TalkBack.
3. Switch the app to English and ask "Can my dog eat grapes?".
4. README: add the recording and a short "How answers are built" section (blocks, the schema,
   the food list, the app).
5. Tag `v0.2.0` and push the tag.
6. In `docs/learning-log.md`, add a milestone summary: the five most important things you learned.

## Acceptance criteria
- [ ] The README shows the recording and explains blocks in a few lines.
- [ ] Reduce motion and a screen reader both work for the verdict card.
- [ ] The recording includes one answer in English.

## Explain it back
1. Walk through what happens from "Czy pies może jeść winogrona?" to the buzz in your hand.
