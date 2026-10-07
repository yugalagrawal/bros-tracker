# Bros Tracker — project notes

Single-file PWA (`index.html`, ~3.9k lines of HTML/CSS/JS) for three friends (Yugal, Vikas, Dushyant) tracking daily habits from Jun 1 to Dec 31, 2026. Data lives in Firebase Realtime Database under `brosTracker` (per-user daily logs keyed `YYYY-MM-DD`, plus `_study`). Deployed from `main` on GitHub (`yugalagrawal/bros-tracker`).

## Working on it
- No build step. Preview with `npx serve .` (see `.claude/launch.json`, `autoPort` is set on the config entry).
- Always bump `CACHE` in `sw.js` when `index.html` changes, or installed copies keep the old code. In a preview, unregister the service worker and clear caches before reloading.
- Preview reads the live Firebase data, so numbers there are real. Do not read or print the `_passwords` node.

## Scoring rules (source of truth is the Rules tab in `index.html`)
- Day score: gym +10, activity tiers (10k +5 / 5k +3 / none 0, from Aug 24), productive +3, protein −3..+3, bad habits (smoke −20, drink −30, junk −10), Good Day bonus +4 (gym + activity + protein 75g+ + no bad habits + productive).
- Gym streak: rolling 5-of-7. Good Day streak lives inside the gym streak window.
- Special points: +25 / +50 on every 10th day of the gym / Good Day streak, Total Points only.
- Missed Log Penalty (effective Sep 14, 2026): a day with no entry at all, once older than yesterday (grace period), scores −63. It breaks the Good Day streak and counts as a no-gym day for the gym streak. Logic: `calcDayScore` / `isMissedLogDay`.

## Quote Book (replaced PR Book)
- 376-quote library (`QUOTES`, moods S/T/W/F). One quote per bro per day, mood picked from their last 7 days.
- `getQuotesForDate` replays every day from `QUOTE_ANCHOR` (2026-09-21) so picks are deterministic. No quote is shown twice to anyone until the library is exhausted (about late Jan 2027), then least-recently-used quotes return.
- Adding quotes reshuffles today's picks; append new ones to the end of `QUOTES`.
- Old PR Book data (`_prBook`) is still in Firebase, untouched.
