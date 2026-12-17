# GoldRush

A gold-per-hour farming tracker for World of Warcraft, in the spirit of KiwiFarm and MoneyLooter. It tracks everything you loot during a farming session, prices it with [Oribos Exchange](https://oribos.exchange) auction data, and shows your gold total and gold per hour live.

**Retail / WoW Forever only.**

## Features
- **Live stats:** session time, items looted, gold from quests, looted cash, item value, gold/hour and gold total.
- **Auction pricing via Oribos Exchange:** each item is valued at its realm (or region) market price. Items without price data fall back to vendor price.
- **Bind on pickup items** are always valued at vendor price, because they can't be auctioned and any market data for them is stale.
- **Flyout panel:** click the small tab on the window's edge to flip out two views:
  - **Recent:** your newest loot first, with each stack's value.
  - **History:** your last 10 sessions with date, zone, duration, total and gold/hour. Hover a row for the full breakdown and scroll with the mouse wheel if they don't all fit.
- **Sessions:** a session runs from Start until you press **Reset**, which saves it to History. Sessions without loot aren't saved. Your live session survives `/reload` and relogging and comes back paused.
- **Window:** draggable and resizable. Position and size are saved. The flyout always matches the window's size and opens on whichever side has room.

## Installation
1. Install [Oribos Exchange](https://oribos.exchange) if you want auction prices (without it GoldRush uses vendor prices only).
2. Get GoldRush: on this page choose **Code > Download ZIP** and extract it, or clone the repo.
3. Put the files in a folder named exactly `GoldRush` inside your client's `Interface/AddOns` folder, so you end up with `Interface/AddOns/GoldRush/GoldRush.toc`. A GitHub ZIP extracts as `GoldRush-main`, so rename it to `GoldRush`.
4. Start the game (or `/reload`) and type `/gr start`.

## Quick start
1. Go farming and press **Start** (or `/gr start`).
2. Watch gold/hour update as you loot. Pause with the same button.
3. Press **Reset** when you're done. The session is saved to **History** in the flyout.

## Commands
`/gr` and `/goldrush` are the same command.

| Command | Effect |
|---|---|
| `/gr start`, `/gr stop`, `/gr reset` | Control the session (reset saves it to History) |
| `/gr show`, `/gr hide` | Show or hide the window |
| `/gr recent`, `/gr history` | Toggle the flyout on that tab |
| `/gr history clear` | Delete all saved sessions |
| `/gr source realm\|region` | Which Oribos Exchange price to use (default: realm) |
| `/gr quality <0-5>` | Items below this quality are valued at vendor price only (0 poor, 1 common, 2 uncommon, ...) |
| `/gr oe <itemID>` | Debug: print what Oribos Exchange returns for an item, e.g. `/gr oe 2589` |

## Troubleshooting
- **"vendor prices only" in the window's title bar:** Oribos Exchange isn't loaded or isn't providing its price function. Make sure it's installed and enabled, then run `/gr oe 2589` to see what it returns.
- **Gold from loot isn't counted:** looted gold is read from the game's localized "Gold / Silver / Copper" messages, so some client languages may not be counted yet.
- **Loot missing inside instances:** chat text the game flags as a restricted "secret value" can't be read and is skipped.

## Known limitations
- The Oribos Exchange link calls its `OEMarketInfo(item, table)` function and reads the `market` and `region` fields. If a client version of Oribos Exchange uses different names, prices fall back to vendor value. `/gr oe` shows what it actually returns.
- History records the zone you were in when you first pressed Start.

## License
MIT. See [LICENSE](LICENSE).
