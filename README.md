# Soulreaper Dry Tracker

**[Open the tracker](https://revolt-devs.github.io/sra-dry-tracker/)**

A single-page tracker for the Old School RuneScape **Soulreaper axe** grind. Enter an RSN and it pulls Desert Treasure II boss kill counts from [Wise Old Man](https://wiseoldman.net), then shows:

- the chance of still having no piece from each boss at your KC, and of being that dry on every missing piece
- how many pieces a player at your KCs would usually have (0/4 to completed)
- the median, average and 90% kills and hours left for each piece
- KC history from Wise Old Man, plotted against the drop rates
- a **luck percentile** for each piece you tick and for the finished axe
- a shareable PNG export

## Using it

Visit the [hosted page](https://revolt-devs.github.io/sra-dry-tracker/), or download `index.html` and open it in a browser. There's no build step and no server.

- **Get latest KC** loads the player and their KC history from Wise Old Man. If Wise Old Man last updated them 15 or more minutes ago, it also asks for an update from the hiscores. If the update can't be made, the page keeps the data it loaded and says why.
- **Start tracking** only appears if Wise Old Man isn't tracking the player. It asks Wise Old Man to add them, so check the spelling first.
- The version and commit at the top of the page show what's live. The commit links to its changes on GitHub. A copy you download from the repository says "local copy" instead.
- The status box says whether data was updated, loaded, only partly refreshed, shown from saved data or not loaded, and why. The line below it shows when the player was last checked and how old the hiscores snapshot is. A note under the chart shows whether history is complete.
- Click a piece's tile at the top of the page, or tick **Have** in the table, when it drops. Click again to untick it. In the table, set **at KC** to the KC it dropped at. This feeds the luck percentile.
- Kills/hr defaults come from the OSRS Wiki money-making guides. Set your own for better time estimates.
- Data is saved per player in your browser's localStorage. Use **Back up data** / **Restore backup** to move it between browsers or devices.

## Going easy on Wise Old Man

The page only contacts Wise Old Man when you click Get latest KC or Start tracking. It never polls or refreshes on its own.

- Updates are only requested if Wise Old Man's data is at least 15 minutes old. The page also sends at most one update per player every 15 minutes, with at least a minute between updates for any players. Start tracking skips the age check but follows the same limits.
- Player details are reused for up to 10 minutes, or until an update is due and allowed, and "player not found" results for 5.
- KC history is fetched in full once. After that, the page only requests history for bosses whose KC went up, starting from the last saved point. If a boss's KC is lower or unranked, its full history is rechecked at most once every 6 hours. History is also fetched in full again if the saved copy doesn't match the page's records or the name moves to another account.
- Requests go one at a time, at least 0.75 seconds apart, with at most 10 a minute. Tabs share these limits and, in browsers with Web Locks, only one tab can load at a time.
- If Wise Old Man refuses an update because it already updated that player in the last minute (RuneLite can do this when you log out), the page loads that data instead. This doesn't pause requests, but the usual update cooldowns still apply.
- Any other rate-limit response (429) stops all requests for as long as Wise Old Man asks, up to 24 hours. If the browser can't read that time, the pause starts at 1 minute and doubles with each 429 in a row, up to 15 minutes.
- Failed GETs are retried once, after a network or server error. Updates are never retried automatically.

These limits run in the browser, so they prevent accidental spam, not deliberate abuse. They're stored separately from your tracker data and aren't included in backups.

## Methodology

Base drop rates from the OSRS Wiki: Duke Sucellus 1/720, The Leviathan 1/768, Vardorvis 1/1,088, The Whisperer 1/512. The hiscores don't separate awakened kills, so base rates are used throughout.

| Stat | Formula |
|---|---|
| Chance of 0 | `(1 − 1/rate)^KC` |
| Median / 90% left | `ln(0.5)` or `ln(0.1)` ÷ `ln(1 − 1/rate)`, counted from now, since drops have no memory |
| Average left | `rate` |
| Pieces expected | Combines the four bosses' independent chances of having each piece |
| Piece luck | `(1 − 1/rate)^dropKC`, the share of players who'd need more kills |
| Full-axe luck | Your total hours (Σ drop KC ÷ kills/hr) compared with 200,000 simulated grinds at the same kills/hr; the share that took longer |
| Scythe (comparison) | 1/172.9 per deathless raid for the team, ÷ team size |

## Contributing

The whole app is in `index.html`. See [CONTRIBUTING.md](CONTRIBUTING.md) before changing saved data or Wise Old Man requests. Please report bugs in [GitHub Issues](https://github.com/revolt-devs/sra-dry-tracker/issues). Issues are public, so don't attach a backup file unless you're happy to share the player names and progress in it.

## License

[MIT](LICENSE)

---

Fan-made and not affiliated with Jagex or Wise Old Man. Your data stays in your browser. The page contacts the Wise Old Man API when you load or update a player, and Google Fonts for its fonts.
