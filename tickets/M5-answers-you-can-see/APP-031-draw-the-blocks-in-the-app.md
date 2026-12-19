---
id: APP-031
title: Draw the blocks in the app
milestone: APP-M5 · Answers you can see
labels: mobile, hands-on
size: M (about 2 h)
depends_on: APP-043
---

# APP-031 · Draw the blocks in the app

## Goal
The Ask screen renders each block with its own component: text, verdict card, steps, myth vs fact
and vet alert. No animation yet; that starts in APP-032.

## Why it matters
This is the end of the wall of text: each kind of answer gets a shape you can take in at a glance.

## You will learn
- Narrowing a union with `switch (block.type)`, and an exhaustive check
  (`const unreachable: never = block`), so a new block type breaks the build instead of showing
  a blank space.
- One small, presentational component per block type.
- Keeping every screen string in one file, so the app is Polish now and could get English later
  without a hunt through components.
- `Linking.openURL` to open a maps search.
- Accessibility basics: `accessibilityRole` and `accessibilityLabel`.

## Steps
1. Create `src/i18n/pl.ts` with every string the app shows (the Ask screen, About and the new
   blocks), and use it everywhere. Labels for levels: "Bezpieczne", "Ostrożnie", "Toksyczne".
2. Create `src/components/blocks/AnswerBlocks.tsx`, which maps each block to a component with a
   `switch` and the `never` check.
3. Components in `src/components/blocks/`:
   - `TextBlockView`
   - `VerdictCard`: an icon, a colour and the level **in words**, never colour alone
   - `StepsView`: numbered steps
   - `MythFactCard`: "Mit" and "Fakt"
   - `VetAlert`: red, with a "Znajdź całodobowego weterynarza" button that opens a maps search
     for "całodobowy weterynarz"
   - `OffTopicCard` (from APP-043): the mascot, the message, and the three example questions as
     buttons that ask them
4. Put the level colours, for light and dark mode, in `src/theme.ts`.
5. Take screenshots of every block on a real phone, in light and dark mode.

## Acceptance criteria
- [ ] Every block type renders, in light and dark mode (screenshots in the pull request).
- [ ] Adding a fake member to the block union makes `tsc` fail in `AnswerBlocks.tsx`.
- [ ] VoiceOver or TalkBack reads the verdict as words ("Czekolada: toksyczne").
- [ ] No Polish text is hard-coded in components; it all comes from `src/i18n/pl.ts`.

## Explain it back
1. How does the `never` check turn a missing case into a compile error?
2. Why must the verdict never rely on colour alone?

## Notes for the AI
Hands-on: the human writes the `switch` and at least `VerdictCard`. Explain, hint and review.
Keep block components presentational: no fetching inside them. A single strings file is enough
for now; do not add an i18n library yet.
