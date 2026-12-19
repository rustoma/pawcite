---
id: APP-034
title: Haptics and a loading mascot
milestone: APP-M5 · Answers you can see
labels: mobile, animation
size: S (about 1 h)
depends_on: APP-033
---

# APP-034 · Haptics and a loading mascot

## Goal
The phone gives a light tap for a safe verdict and a stronger buzz for a toxic one, and a small
dog animation plays while an answer loads.

## Why it matters
You can feel the answer before you read it, and waiting looks friendly instead of frozen.

## You will learn
- `expo-haptics`: `notificationAsync` with `Success`, `Warning` and `Error`.
- `lottie-react-native`: playing an animation exported from After Effects as JSON.
- Asset licences: free animations on LottieFiles use the Lottie Simple License, which allows
  commercial use and encourages credit. Always check the animation's own page.

## Steps
1. `npx expo install expo-haptics lottie-react-native`
2. When a verdict block appears: `Success` for safe, `Warning` for caution, `Error` for toxic.
3. Find a free dog animation on LottieFiles (for example "dog sniffing") and save it in
   `assets/animations/`. Check its file size; smaller is better.
4. Create `assets/animations/CREDITS.md` with the file name, the creator, a link and the licence.
5. Show the animation while an answer loads. With reduce motion on, show its first frame as a
   still image.

## Acceptance criteria
- [ ] Safe, caution and toxic feel different on a real phone.
- [ ] The animation plays while loading and stops when the answer arrives.
- [ ] `CREDITS.md` lists every animation file with its licence.

## Explain it back
1. Why should the haptic match the meaning of the verdict, not just "something happened"?
2. What must you check before using an animation you downloaded?

## Notes for the AI
The human chooses the animation and records its creator; do not invent names or links. Haptics do
not work in simulators, so test on a device.
