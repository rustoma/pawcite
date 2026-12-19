---
id: APP-036
title: Polish or English
milestone: APP-M5 · Answers you can see
labels: mobile, api, python
size: M (about 2 h)
depends_on: APP-035
---

# APP-036 · Polish or English

## Goal
The app opens in English on a phone set to English and in Polish otherwise. A switch overrides
that choice and is remembered, and answers come back in the chosen language.

## Why it matters
People who move to Poland have the same questions, plus a harder one: who do I call here? PawCite
can explain Polish rules and local help in English. Polish stays the default.

## You will learn
- `expo-localization`: `getLocales()` tells you the phone's languages.
- Type-checked translations without a library: `en.ts` must have exactly the same keys as
  `pl.ts`, so a missing English string is a compile error.
- `@react-native-async-storage/async-storage`, which works like `localStorage` but is async.
- A React context for an app-wide setting (the same pattern as on the web).
- Sending the language to the API, so the model writes in it, instead of translating answers in
  the app.

## Steps
1. `npx expo install expo-localization @react-native-async-storage/async-storage`
2. Create `src/i18n/en.ts` with every key from `pl.ts`, typed so that TypeScript rejects a
   missing or extra key (for example `satisfies Record<keyof typeof pl, string>`).
3. Create a `LanguageProvider`: start from the saved choice if there is one; otherwise use `en`
   when the phone's first language is English, and `pl` for everything else. `setLanguage` saves
   the choice.
4. On the About screen, add a switch labelled "Język / Language" with the options "Polski" and
   "English".
5. API:
   - `AskRequest.language: Literal["pl", "en"] = "pl"`;
   - the system prompt takes the language and adds one rule: in English, name Polish
     institutions with the Polish name in brackets, for example "city guard (straż miejska)",
     so the user knows what to ask for;
   - food entries get `headline_en` and `why_en`, and the English vet alert reads "If your dog
     has already eaten this, contact a vet now.";
   - tests: every food entry has both languages, the no-amounts rule covers the English text,
     every toxic `headline_en` starts with "No", and `language="en"` gives English blocks.
6. Regenerate the API client (`npm run gen:api`) and send the language with every question.
7. On your phone, try both languages, then restart the app and check that your choice stayed.

## Acceptance criteria
- [ ] A phone set to English opens the app in English; any other phone language opens it in Polish.
- [ ] The switch overrides the phone's language and survives a restart.
- [ ] Removing a key from `en.ts` makes `tsc` fail.
- [ ] "Can my dog eat grapes?" in English returns English blocks, with the verdict from the food list.

## Explain it back
1. How does TypeScript catch a missing English string?
2. Why does the API need the language, instead of the app translating the answer?
3. Why keep the Polish names of institutions in English answers?

## Notes for the AI
Two languages with one file each are enough, so do not add an i18n library yet. The food list's
English text follows the same rules as the Polish text: checked by the human, in their own words,
and no amounts.
