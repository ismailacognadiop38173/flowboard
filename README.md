# Flowboard

A calm, mobile-first focus workspace built with vanilla HTML, CSS, and JavaScript — no frameworks, no build step, no external assets.

## Features

- Pomodoro timer plus a 90-minute Deep Work mode
- Compact GPU-friendly progress bar, mode tabs, session dots, chime and subtle celebration
- Task manager with filters, progress tracking and local persistence
- Score page: points, levels, today's score, daily streak, 7-day chart, stats and recent activity
  - Focus: 1 pt/min (25 pts per session)
  - Deep work: 2 pt/min (180 pts per session)
  - Completed task: +5 pts
- Quick notes with autosave
- Mobile tab bar (Timer / Tasks / Notes / Score) with a sliding iOS-style indicator and swipe navigation
- Smooth native-feeling polish:
  - Theme applied before first paint (no flash on load)
  - View Transition crossfade when switching theme
  - Minimal DOM updates while the timer runs
  - Task toggles update in place, preserving scroll and focus
  - Momentum scrolling, safe-area support, reduced-motion support, touch-friendly targets
- Automatic light/dark theme following the system, with manual toggle and persistence

## Live site

https://ismailacognadiop38173.github.io/flowboard/

Published with GitHub Pages from `index.html` at the repository root.

## Run locally

Open `index.html` directly in a browser, or serve it with:

```bash
python3 -m http.server 8000
```
