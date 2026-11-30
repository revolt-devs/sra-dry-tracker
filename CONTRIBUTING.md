# Contributing

The app is one static file, `index.html`, with inline CSS and JavaScript. To work on it, edit the file and open it in a browser. When `main` is pushed, `.github/workflows/pages.yml` adds the commit link and publishes the page. WOM means [Wise Old Man](https://wiseoldman.net).

**Use fake WOM responses to test failures, rate limits and repeated requests.** Never trigger a rate limit (429) on the live API, and never put an API key in the page.

## Don't break these

- **localStorage key `srdry.v1`** and the backup JSON format (`{rsn, rows, hist, mode, users:{<key>:{name,kc,have,at,hist,updated}}}`). Renaming either orphans saved data and old backups. If the schema has to change, add a migration instead.
- **localStorage key `srdry.net.v1`** holds cooldowns, the 429 pause and cache records. Keep it out of `srdry.v1` and backups. Restoring a backup clears the restored players' cache records, but must keep cooldowns and the 429 pause.
- **All WOM requests go through `wom()`**, which saves limits *before* sending. Don't call `fetch` anywhere else. The limits are set in `LIM`; if you change them, update the README and any on-screen text that mentions them.
- **Don't use `users[].updated` as a cache time.** It changes on every save. Use `d.at` in `srdry.net.v1`. A boss's history is only trusted if its fingerprint (`fp`) matches the saved points, because another tab can overwrite `srdry.v1`.
- **Load results go to the player the load started with**, not whoever is on screen when they arrive.
- **Every load must end with a clear result** in the status box. Countdowns stay outside that box so screen readers don't announce every tick.
- **Only Start tracking may send an update without loading the player first.** WOM's update request can add new players, so a typo must not reach it from Get latest KC.
- **Bump the version** (`v1.1` at the top of `index.html`) with each change users will notice. Don't type in a commit hash or change the `local copy` link. The deploy replaces it, and stops if it can't find it exactly once.
- **Player keys** are normalized as lowercase with spaces, `_` and `-` collapsed together, matching how OSRS treats names.
- **Drop rates** are hard-coded: Duke 1/720, Leviathan 1/768, Vardorvis 1/1,088, Whisperer 1/512, scythe 1/172.9 per team. If Jagex changes them, update `BOSSES`, the README and the tooltips together.
- **Clean all saved or restored data** with `cleanUsers()` and `cleanHist()` before using it, and check a backup before changing saved data. Escape any text added with `innerHTML`.
- **The Content Security Policy** in `index.html` only allows connections to WOM, plus Google Fonts for styles and fonts. Update it if the page needs another service, and update the privacy text in the README and footer too.

## Known limitations

- The hiscores lump awakened and normal kills together, so all math uses base rates.
- An unranked boss (hiscores returns `-1`) counts as 0 KC, and the status line says so.
- KC history only goes back to when WOM started tracking the player.
- WOM rate-limits per IP, so people on the same network share a limit. Not counting retries, loading a new player makes 5 requests (details, then history for each boss), or 6 if WOM's data is at least 15 minutes old and an update is sent. With complete history and all four bosses ranked, a repeat click makes 0 until the saved details expire or an update is due and allowed. After that, it makes 1, or 2 with an update, plus 1 for each boss whose KC went up. Start tracking makes 5. The page's limit of 10 a minute can cut off history when two new players are loaded within a minute. Clicking again later fetches the rest. If WOM refuses an update with a 429 and the code `PLAYER_IS_RATE_LIMITED` (the player was updated in the last minute), the page makes 1 extra request to load that data and doesn't pause. Any other 429 pauses all requests and shows when to try again.
- The limits run in the browser, so they prevent accidental spam, not deliberate abuse. Without Web Locks, tabs still share saved limits, but two tabs can load at once and occasionally get past a limit. If storage is blocked, limits only last until the page is reloaded.
- Each tab saves all of `srdry.v1`, so edits in an older tab can overwrite newer ones. Missing history is detected and fetched again on the next click of Get latest KC, but ticks and drop KCs aren't recovered.
- The scythe row treats hard-mode ToB like normal mode and assumes no deaths.
- All project sites on `revolt-devs.github.io` share localStorage. Keep the `srdry.` prefix, and never call `localStorage.clear()` on any of those sites.
