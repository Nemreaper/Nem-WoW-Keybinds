# Nem WoW Keybinds

Find a consistent keybind layout and matching macros for your WoW class, in PvE or PvP.

[Download PvE keybinds](https://raw.githubusercontent.com/Nemreaper/Nem-WoW-Keybinds/main/Nem%20Keybinds%20-%20PvE.xlsx) · [Download PvP keybinds](https://raw.githubusercontent.com/Nemreaper/Nem-WoW-Keybinds/main/Nem%20Keybinds%20-%20PvP.xlsx)

![Rogue PvE worksheet excerpt showing base and Shift keys for Assassination, Outlaw and Subtlety](Docs/Images/Keybinds-PvE.png)

*PvE: the Rogue rotation and burst section, rendered from `Rogue!A1:F18` in the public PvE keybind workbook. [Open at full size](Docs/Images/Keybinds-PvE.png).*

![Rogue PvP worksheet excerpt showing the corresponding base and Shift keybind layout](Docs/Images/Keybinds-PvP.png)

*PvP: the same worksheet range in the PvP workbook. These are readable excerpts of the published cells, not screenshots of an in-game addon. [Open at full size](Docs/Images/Keybinds-PvP.png).*

## Start here

1. Choose **PvE** for dungeon and raid layouts, or **PvP** for player-versus-player layouts.
2. Open the `.xlsx` in Excel or a compatible spreadsheet viewer. Read **Binds**, then open your class tab and find your spec column.
3. Set the keys in WoW. For a macro, open the matching **Nem Macros** workbook, find the class tab and copy the body from column B into WoW's macro editor.

**Keybinds** explain what goes on each key. **Macros** contain the commands you can assign to those keys. The keybind workbook includes quick references, while the separate macro workbook contains the full collection. These files are references, not an automatic installer.

The published layouts target WoW Retail **12.1.7**, covering 13 classes and 40 specs. Check the testing status below and adapt items, racials and trinkets to your character.

## Files

| File | What it is |
|---|---|
| [Nem Keybinds - PvE.xlsx](Nem%20Keybinds%20-%20PvE.xlsx) | Dungeon and raid layouts for all 40 specs, with a Binds overview and 114 quick-reference macro entries. |
| [Nem Macros - PvE.xlsx](Nem%20Macros%20-%20PvE.xlsx) | Full PvE macro collection with 441 entries across 13 class tabs and Shared Macros. |
| [Nem Keybinds - PvP.xlsx](Nem%20Keybinds%20-%20PvP.xlsx) | PvP layouts for all 40 specs, with a Binds overview and 29 quick-reference macro entries. |
| [Nem Macros - PvP.xlsx](Nem%20Macros%20-%20PvP.xlsx) | Full PvP macro collection with 524 entries across 13 class tabs and Shared Macros. |

Click a file, then **Download raw file** (the download icon at the top right).

## Using the PvE layout

Start with your class tab. The dark row shows the base key and the lighter row below shows Shift. The Binds tab explains the shared roles. Filter the PvE Macros tab by class for quick reference. For the full collection, open Nem Macros - PvE.xlsx, check the class tab and Shared Macros, and copy the macro body from column B.

F10 through F12 hold a health potion, combat potion and flask. Shift uses the same keys for Emergency Soul Link, weapon oil and food. Replace the sample items, racial and Ctrl+T trinket with your own.

Macros marked PvE Smart try your living hostile focus first. Without one, they use `/targetenemy`, attempt the spell, then try to restore the previous target. This can clear your focus. You choose when to press the key.

## Status

- The PvE layout follows the Subtlety Rogue and Marksmanship Hunter profiles. All 40 specs were checked offline against Mythic+ and raid talent data on 2026-12-15. In-game testing is incomplete.

- Rogue and Hunter are maintained by hand and played every season.
- The other 11 PvP class layouts are built from live build data (u.gg Solo Shuffle, murlok.io) and Wago spell tables, and were audited on 2026-12-15 against 12.1.7. Corrections from mains of those classes are welcome: open an issue.
