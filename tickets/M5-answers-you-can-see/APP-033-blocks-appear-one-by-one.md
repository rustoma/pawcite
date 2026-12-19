---
id: APP-033
title: Blocks appear one by one
milestone: APP-M5 · Answers you can see
labels: mobile, animation
size: S (about 1 h)
depends_on: APP-032
---

# APP-033 · Blocks appear one by one

## Goal
Answer blocks fade and slide in one after another, the old answer leaves when you ask again, and
a skeleton shows while you wait.

## Why it matters
An answer that builds up piece by piece feels quick and is easier to follow than one big jump.

## You will learn
- Staggered layout animations: `FadeInDown.delay(index * 80)`.
- `exiting` animations when a new answer replaces the old one.
- Skeletons versus spinners: a skeleton shows the shape of what is coming.

## Steps
1. In `AnswerBlocks`, wrap each block in an `Animated.View` with
   `entering={FadeInDown.delay(index * 80)}` and `exiting={FadeOut}`.
2. Give each block a stable `key` (its index and type are enough for one answer).
3. Add a `SkeletonCard`: grey rounded shapes that pulse gently while a request is in flight. No
   pulse when reduce motion is on.
4. Ask two questions in a row and watch the old answer leave and the new one arrive.

## Acceptance criteria
- [ ] Blocks arrive in order with a short stagger, and the old answer leaves cleanly.
- [ ] With reduce motion on, blocks appear without movement.

## Explain it back
1. Why does a React `key` matter for entering and exiting animations?
