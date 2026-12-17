# GoldRush

Gold-per-hour farming tracker for World of Warcraft, in the spirit of KiwiFarm and MoneyLooter. **Retail / WoW Forever only.** Looted items are priced through the [Oribos Exchange](https://oribos.exchange) addon, with a vendor-price fallback.

## Features
- Session timer with pause/resume
- Tracks looted items, looted gold and quest gold
- Prices items via Oribos Exchange (realm or region value), falling back to vendor price
- Gold total and gold/hour
- Draggable, resizable window; position and size are saved
- **Flyout panel** (click the small tab on the window's edge, or use `/gr recent` / `/gr history`). It always matches the main window's size and opens on whichever side has room.
  - **Recent**: your newest loot first, with value
  - **History**: your last 10 sessions (date, zone, duration, total, gold/hour). Hover a row for the full breakdown; scroll with the mouse wheel if they don't all fit.
- Your current session survives `/reload` and relogging (restored paused)

## Sessions and history
A session runs from the first Start until you press **Reset**. Reset saves the session to History and starts a fresh one. Sessions with no loot or gold are not saved. Item values in History are snapshotted when the session is saved, so later price changes don't rewrite old sessions.

## Commands
| Command | Effect |
|---|---|
| `/gr start`, `/gr stop`, `/gr reset` | Control the session (reset saves it to History) |
| `/gr show`, `/gr hide` | Show or hide the window |
| `/gr recent`, `/gr history` | Toggle the flyout on that tab |
| `/gr history clear` | Delete all saved sessions |
| `/gr source realm\|region` | Which Oribos Exchange value to use |
| `/gr quality <0-5>` | Items below this quality use vendor price only |
| `/gr oe <itemID>` | Debug: print what Oribos Exchange returns for an item |

## Known limitations
- The Oribos Exchange integration calls `OEMarketInfo(item, table)` and reads `market` / `region`. Verify with `/gr oe 2589`.
- Looted gold is parsed from the client's localized Gold/Silver/Copper strings; some locales may not count it.
- Chat text flagged as a restricted "secret value" is skipped.
