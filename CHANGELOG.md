# Turf Matchmaking 1.7.4

More reliable searching and recovery, plus a new setting for connection errors.

## What's new

- **Auto Recover Connection Errors** (M > Match > After Match), ON by default, same as before. With it OFF, Turf stays on a Lost Connection screen instead of searching on its own. A search you started with F3 or Find Game still retries failed joins until you are in a lobby.
- **The lobby you click is the lobby you join.** Turf no longer swaps in a different lobby, and if you click twice, the last click wins.
- Filter changes made during a search are used for the final check before joining.
- **Cancel** stops everything, including a target map hunt that was about to start.
- Automatic retries respect a whitelist hold; only your own search overrides it.
- Holding the search hotkey no longer starts repeated searches.

## Fixes

- A full browser storage could stop Turf from joining a matching lobby. Joining now works anyway.
- Short notification colors such as `#F00` are kept after a reload.
- Target Map Hunting could stop starting after an interrupted attempt.
- Target Map Hunting shows plain **HUNTING** again, without the map name.

## Updating

- **Kute:** updates automatically. The new version starts on your next reload. If you turned Automatic Updates off, use **M > Settings > Script Updates > Install Update**.
- **Other clients (Crankshaft, Glorp, KCC) and userscript managers:** download `TurfMatchMaking1.7.4.js`, install it and disable or remove the old version, then reload.

Settings, presets and player lists are kept.
