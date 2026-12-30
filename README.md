# FocusForge ✳

A student-first study planner and focus companion with a cinematic 3D interface, Google sign-in, a Pomodoro timer, local-first task planning and lightweight progress insights.

## Features

- Responsive dashboard with a Three.js animated focus sculpture.
- Premium sign-in experience with Firebase Authentication and Google sign-in.
- Persistent Firebase authentication session and sign-out.
- Pomodoro timer: 25-minute focus, 5-minute short break, 15-minute long break.
- Add, complete, filter and delete tasks with subject and priority.
- Daily focus time, completed-task progress and session counts.
- Weekly focus-minute chart and a personal daily intention.
- Task and focus data persist in browser localStorage on the current device.
- Reduced-motion mode and a CSS fallback if WebGL is unavailable.

## Live app

https://amxn00.github.io/FocusForge/

## Run locally

Open `index.html` through a local static server (for example `python -m http.server 4173`) and visit `http://localhost:4173/`.

## Configuration

The Firebase web app configuration is in `auth.js`. Google sign-in must be enabled in the Firebase Authentication sign-in providers, and the deployed hostname must be listed under Firebase Authentication → Settings → Authorized domains.

## Notes

Three.js, Firebase SDK modules and Google Fonts are loaded from public CDNs. Authentication is handled by Firebase. Task and focus data currently stay in browser localStorage and are not synced between devices or stored per-user in a cloud database. The timer continues while the tab is in the background, but completed sessions are recorded only when the timer reaches zero.
