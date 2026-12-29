# Stride

A running app for people starting from zero. It asks for your goal, starting point and available days, builds a weekly plan, and guides each walk/run session.

**[Live web demo](https://fmicieli.github.io/stride/)** · **[Design case study](https://fmicieli.github.io/projects/stride)**

The app's interface is in Spanish. You can go through the onboarding without creating an account.

## Screens (Figma designs)

<p>
  <img src="https://fmicieli.github.io/projects/stride/wireframes-hifi/b1-hoy.png" width="220" alt="Today screen with the day's workout">
  <img src="https://fmicieli.github.io/projects/stride/wireframes-hifi/b2-progreso.png" width="220" alt="Progress screen with streak and history">
  <img src="https://fmicieli.github.io/projects/stride/wireframes-hifi/b3-logros.png" width="220" alt="Achievements screen">
</p>

## Features

- Onboarding that turns a goal and a starting level into a training plan
- Guided sessions with run and walk intervals: bell cues, plus spoken callouts for the last seconds of each segment and the end of the workout
- Progress, history, streak and achievements
- Sign in with email or Google (web)
- Installable as a PWA

Distance is currently estimated from elapsed time; there is no GPS tracking.

## Stack

- React Native 0.81 with Expo 54, React 19, TypeScript
- React Navigation
- Firebase Authentication and Firestore, AsyncStorage
- React Native Web, deployed to GitHub Pages with GitHub Actions

## Run it locally

Requires Node.js 20 or newer.

```bash
npm ci
npm run web
```

`src/config/firebase.ts` points to the demo Firebase project. Replace it with your own config to use a separate database.

## How I work with AI

I built Stride with Claude Code. I design the flows and screens in Figma, decide what gets built and how it should behave, and review the result before it ships. Many commits carry a `Co-Authored-By: Claude` trailer.
