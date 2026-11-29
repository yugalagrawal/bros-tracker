<div align="center">

# Bro's Tracker 💪

**A gamified habit tracker where friends keep each other honest.**

[Live app](https://bros-tracker.vercel.app) · [Deploy guide](./DEPLOY.md)

![Firebase](https://img.shields.io/badge/Firebase-ffca28?logo=firebase&logoColor=black) ![PWA](https://img.shields.io/badge/PWA-5a0fc8?logo=pwa&logoColor=white) ![Vanilla JS](https://img.shields.io/badge/Vanilla_JS-f7df1e?logo=javascript&logoColor=black)

</div>

**The product idea:** accountability only works if cheating is awkward. So nothing counts until the other members verify it, and a live leaderboard plus auto-generated trash talk keeps the habit fun for six months straight.

A gamified fitness & habit tracker built for a 3-person friend-group accountability challenge (June–December grind).

## Features

- **Points engine** across gym sessions, study time, and "good day" habits, scored in cycles with streak tracking for both gym and good-day streaks
- **Peer approval workflow** — every logged activity gets verified/voted on by the other members before it counts, so no one can just claim points
- **Live leaderboard** synced in real time across everyone's phones via Firebase Realtime Database
- **Auto-generated trash talk** based on current standings 😏
- **Installable as a PWA** — add to home screen and it runs like a native app, offline-capable via a service worker

## Stack

Vanilla JS/HTML/CSS · Firebase Realtime Database · PWA (manifest + service worker)

## Setup

See [DEPLOY.md](./DEPLOY.md) for the full Firebase + GitHub Pages deployment walkthrough.
