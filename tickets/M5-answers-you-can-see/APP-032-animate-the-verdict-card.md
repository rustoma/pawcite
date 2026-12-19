---
id: APP-032
title: Animate the verdict card
milestone: APP-M5 · Answers you can see
labels: mobile, animation
size: M (about 1.5 h)
depends_on: APP-031
---

# APP-032 · Animate the verdict card

## Goal
The verdict card pops in, a marker slides along a safe–caution–toxic bar to the right place, and
nothing moves when the phone's "reduce motion" setting is on.

## Why it matters
Motion makes the answer readable at a glance: you see "toxic" before you read a word.

## You will learn
- Reanimated 4 runs animations on the **UI thread**, so they stay smooth while JavaScript is busy
  (like CSS transitions handled by the browser's compositor, not a `setInterval`).
- Shared values (`useSharedValue`), `useAnimatedStyle`, `withSpring` and `withTiming` (close to
  Framer Motion's `animate` with springs).
- Layout animations: `entering={ZoomIn}` on an `Animated.View`.
- `useReducedMotion()`, and why motion must always be optional.

## Steps
1. Check `mobile/package.json` for `react-native-reanimated` and `react-native-worklets`. If they
   are missing: `npx expo install react-native-reanimated react-native-worklets`.
2. Wrap `VerdictCard` in an `Animated.View` with `entering={ZoomIn.springify()}`.
3. The level bar: three segments and a marker. Measure the width with `onLayout`, then animate a
   shared value with `withSpring` to 1/6, 1/2 or 5/6 of it.
4. For toxic, a short icon wobble (`withSequence` of small `withTiming` rotations).
5. If `useReducedMotion()` is true, set the final positions straight away.
6. Turn on reduce motion on your phone and check the card shows the same information.

## Acceptance criteria
- [ ] The animation is smooth on a real phone (about 60 fps in the dev menu's performance monitor).
- [ ] With reduce motion on, nothing moves and the information is the same.
- [ ] A screen recording of the card is in the pull request.

## Explain it back
1. What runs on the UI thread, and what runs on the JavaScript thread?
2. Why does `useAnimatedStyle` need its function to be a worklet?

## Notes for the AI
Explain the UI thread and the JavaScript thread with a browser analogy before any code. Check the
docs for the installed Reanimated 4.x version, because some APIs changed from 3.x (worklets now
come from `react-native-worklets`). For each effect, pick either a CSS-style animation or the
worklet API and say why; do not build the same effect twice.
