# RollFor

A World of Warcraft (1.12.1) addon that automates rolling for items, with soft-res
integration via [raidres.top](https://raidres.top).

## Installation

1. Download the latest `RollFor-<version>.zip` from the
   [Releases](https://github.com/Rothiss/RollFor/releases) page.
2. Extract it into `<WoW>/Interface/AddOns/` so that you end up with
   `Interface/AddOns/RollFor/RollFor.toc`.
3. Reload the UI (`/reload`) or restart the client.

## New in this fork

This fork adds the following on top of the original RollFor:

* New options GUI — Ctrl-click the minimap icon or type `/rfo`.
* Winners window — Shift-click the minimap icon or type `/rfw`.
  * Right-click headers to customize filters, click headers to sort, right-click a
    roll type to change it.
* Roll popup broadcast to every group/raid member who has the addon, when the loot
  master starts a roll.
  * Enable with `/rf config client show-roll Eligible` or `Always`.
  * `/rf config client` lists the other client options.
* Keybindings to toggle the options, SR-import, and winners windows.
* `/pl` +1 tracking for main-spec rolls (`/rf config handle-plus-ones`,
  `/rf config plus-one-prompt`).
* Option to show player roles in the roll popup (`/rf config show-player-roles`).
* Quick-award via Shift-click / Ctrl-click on the award button (with optional
  confirmation).
* `/rf config auto-class-announce` — announce class restrictions on items.
* `/rf config auto-tmog` — disable the transmog roll option on trash loot.
* `/rf config loot-frame-cursor` — position the loot frame at the cursor.
* Tracks raid trades.

## Demo

### Classic look

<img src="https://github.com/sica42/roll-for-vanilla/blob/master/docs/classic-look.png?v=2">

Enable: `/rf config classic-look`

See it in action: https://youtu.be/G37j5XXBKxs

---

### Overview

The addon shows the soft-resed items in the loot list. The Master Looter raid-rolls
the trash item, then rolls the non-SR items, then the SR items.

<img src="https://github.com/sica42/roll-for-vanilla/blob/master/docs/bindings.gif?v=2" alt="overview" style="width:1350px;height:350px">

Fullscreen: https://youtu.be/f5nY-CxreIM

---

### Tie roll

The addon detects that an item is soft-reserved by two players, restricts rolling to
those players, and resolves the tie automatically.

<img src="https://github.com/sica42/roll-for-vanilla/blob/master/docs/gui-sr-tie.gif" alt="soft-res rolling" style="width:1024px;height:380px">

---

### Two top rolls win

Two identical items drop. The addon selects both and performs a "two-top-rolls-win"
roll, then presents individual award buttons for each winner.

<img src="https://github.com/sica42/roll-for-vanilla/blob/master/docs/two-items.gif" alt="two top rolls win" style="width:1100px;height:306px">

---

See the whole thing: https://youtu.be/vZdafun0nYo

## Features

### Fully SR-integrated loot list
<img src="https://github.com/sica42/roll-for-vanilla/blob/master/docs/loot-list.gif" alt="SR-integrated loot list" style="width:720px;height:350px">

---

### Automatically enables Master Loot when a boss is targeted
Disable with:
```
/rf config auto-master-loot
```

---

### Shows the loot that dropped (and who soft reserved)
<img src="https://github.com/sica42/roll-for-vanilla/blob/master/docs/dropped-loot.gif" alt="Shows dropped loot" style="width:720px;height:350px">

---

### Makes the Master Loot window pretty and safe
* one window with players sorted by class
* adds a confirmation window

<img src="https://github.com/sica42/roll-for-vanilla/blob/master/docs/master-loot-window.gif" alt="Pretty Master Loot window" style="width:720px;height:350px">

---

### Fully automated
* Detects when someone rolls too many times and ignores the extra rolls.
* If multiple players roll the same number, it shows it and waits for them to re-roll.

<img src="https://github.com/sica42/roll-for-vanilla/blob/master/docs/tie-winners.gif" alt="Tie winners" style="width:720px;height:350px">

---

### Soft-res integration
* Integrates with [raidres.top](https://raidres.top) (1.12.1).
* The minimap icon shows soft-res status and who has not soft-resed.
* Fully automated (shows who soft-resed; only accepts rolls from players who SR).

---

### And more
* Supports "two top rolls win".
* Supports raid rolls.
* Supports offspec rolls (`/roll 99`).
* Supports transmog rolls (`/roll 98`).
* Automatically resolves tied rolls.
* Highly customizable — see `/rf config` and `/rf config help`.

<img src="https://github.com/sica42/roll-for-vanilla/blob/master/docs/raid-roll.gif" alt="Raid roll" style="width:720px;height:350px">

---

## Commands

| Command | Description |
|---|---|
| `/rf <item link>` | Roll for an item |
| `/rf 2x<item link>` | Roll for 2 items (two top rolls win) |
| `/arf <item link>` | "All roll for" — ignore SR and let everyone roll |
| `/rr <item link>` | Raid-roll an item from your bags |
| `/irr <item link>` | Insta raid-roll an item from your bags |
| `/sr` | Open the soft-res import window |
| `/srs` | Show soft-resed items |
| `/src [a\|aw]` | Check SR status (`a` = announce, `aw` = announce to raid warning) |
| `/sro` | SR override — fix mistyped player names |
| `/ssr` | Show sorted rolls |
| `/fr` | Finish the current roll early |
| `/cr` | Cancel the current roll |
| `/htr` | Show how to roll |
| `/rfr` | Reset dropped-loot announcements |
| `/rfw` | Toggle the winners window |
| `/rfo` | Toggle the options GUI |
| `/pl [add\|rm <player> <item>]` | Track +1s |
| `/rf config [cmd]` | View/change settings — see `/rf config help` |
| `/rf versioncheck [guild]` | Check addon versions in the group (or guild) |
| `/rf client enable` | (Master looter) force-enable the roll popup on clients |

Keybindings are also available to toggle the options, SR-import, and winners windows.

## Soft-Res setup

1. Create a soft-res list at https://raidres.top.
2. Ask raiders to add their items.
3. When ready, lock the raid and click the **RollFor export** button.
4. Click **Copy RollFor data to clipboard**.

<img src="https://github.com/sica42/roll-for-vanilla/blob/master/docs/raidres-export.jpg" alt="Raidres export" style="width:720px;height:350px">

5. Click the minimap icon or type `/sr`.
6. Paste the data into the window.
7. Click **Import!**.

<img src="https://github.com/sica42/roll-for-vanilla/blob/master/docs/raidres-copy-to-clipboard.jpg" alt="Raidres copy to clipboard" style="width:720px;height:350px">

<img src="https://github.com/sica42/roll-for-vanilla/blob/master/docs/softres-import.jpg" alt="softres-import" style="width:720px;height:350px">

The addon will tell you the status of the SR import. Hover over the minimap icon to
see who has not soft-resed.

The minimap icon is **green** when everyone in the group has soft-resed, **orange**
when someone has not, **red** when your soft-res data is outdated, and **white** when
there is no soft-res data.

To update, repeat the process and re-import the data.

### Soft-Res data format

The SR data from *Raidres* is a **Base64** encoded **JSON**. Decode it to see what's
inside.

---

### Fixing mistyped player names in SR setup

Players sometimes mistype their nickname, e.g. `Johnny` in game becomes `Jonnhy` on
raidres.top. The addon fixes simple typos like that automatically and handles
special characters. When it can't match a name, fix it manually with `/sro`
(SR Override).

---

## Shoutouts

Thank you to:
* **Turtle WoW devs** for the amazing content.
* **Itamedruids** for *Raidres* and adding the export function.
* My fellow raiders (too many to mention).
* All bug reporters, testers, and feature suggesters.

## Need more help?

Report issues at https://github.com/Rothiss/RollFor/issues.
