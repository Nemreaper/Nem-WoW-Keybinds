# Nem WoW Keybinds

Consistent PvE and PvP keybind layouts and macros for all 13 World of Warcraft classes and 40 specs (Retail 12.1.7).

[Download all workbooks (ZIP)](https://github.com/Nemreaper/Nem-WoW-Keybinds/releases/latest) · [Download PvE keybinds](https://raw.githubusercontent.com/Nemreaper/Nem-WoW-Keybinds/main/Nem%20Keybinds%20-%20PvE.xlsx) · [Download PvP keybinds](https://raw.githubusercontent.com/Nemreaper/Nem-WoW-Keybinds/main/Nem%20Keybinds%20-%20PvP.xlsx) · [Nem's Nexus Discord](https://discord.gg/jCp23AmQ6P)

![Nem WoW Keybinds cover showing the PvE and PvP keybind workbooks](images/cover.png)

*Branded overview of the PvE and PvP keybind workbooks. The worksheet excerpts below are rendered from the published cells.*

<details>
<summary>Worksheet excerpts</summary>

![Rogue PvE worksheet excerpt showing base and Shift keys for Assassination, Outlaw and Subtlety](Docs/Images/Keybinds-PvE.png)

*PvE: the Rogue rotation and burst section, rendered from `Rogue!A1:F18` in the public PvE keybind workbook. [Open at full size](Docs/Images/Keybinds-PvE.png).*

![Rogue PvP worksheet excerpt showing the corresponding base and Shift keybind layout](Docs/Images/Keybinds-PvP.png)

*PvP: the same worksheet range in the PvP workbook. These are readable excerpts of the published cells, not screenshots of an in-game addon. [Open at full size](Docs/Images/Keybinds-PvP.png).*

</details>

<details>
<summary>Macro workbook excerpts: PvE and PvP interrupts and poisons</summary>

![Rogue PvE macro cells showing the full Kick PvE focus sequence, LP PvE poison sequence, and Meld macro](Docs/Images/Macros-PvE.png)

*PvE: `Rogue!A14:B16` from [Nem Macros - PvE.xlsx](Nem%20Macros%20-%20PvE.xlsx). Kick PvE checks a living hostile focus before its target-switching sequence. LP PvE and Meld show the adjacent poison and stealth entries. [Open at full size](Docs/Images/Macros-PvE.png).*

![Rogue PvP macro cells showing Shift-focus Kick, the alternate Kick PvE sequence, and separate LP PvE and LP PvP poison sequences](Docs/Images/Macros-PvP.png)

*PvP: `Rogue!A16:B19` from [Nem Macros - PvP.xlsx](Nem%20Macros%20-%20PvP.xlsx). Kick uses Shift for a hostile focus. The adjacent rows include the PvE alternative and separate lethal-poison sequences for each mode. [Open at full size](Docs/Images/Macros-PvP.png).*

*Rendered from the published cells with the workbook's dark header, Rogue-yellow rule, alternating fills, and monospace macro text. The worksheet title is repeated above each excerpt. Text is unchanged, with widths and row heights adjusted for readability. Copy macros from column B in the workbooks to preserve command line breaks.*

</details>

## Download and install

These files are spreadsheet references for World of Warcraft Retail **12.1.7**, not an in-game addon or auto-installer. Download all four workbooks together from the [latest GitHub release](https://github.com/Nemreaper/Nem-WoW-Keybinds/releases/latest), or click any individual file below and select **Download raw file** (top right).

| File | Contents |
|---|---|
| [Nem Keybinds - PvE.xlsx](Nem%20Keybinds%20-%20PvE.xlsx) | Dungeon and raid layouts for all 40 specs, Binds overview, and 114 quick-reference macros. |
| [Nem Macros - PvE.xlsx](Nem%20Macros%20-%20PvE.xlsx) | Full PvE macro set with 441 entries across 13 class tabs and Shared Macros. |
| [Nem Keybinds - PvP.xlsx](Nem%20Keybinds%20-%20PvP.xlsx) | PvP layouts for all 40 specs, Binds overview, and 29 quick-reference macros. |
| [Nem Macros - PvP.xlsx](Nem%20Macros%20-%20PvP.xlsx) | Full PvP macro set with 524 entries across 13 class tabs and Shared Macros. |

## Usage

1. Open the **PvE** or **PvP** keybind workbook in Excel or a compatible spreadsheet viewer.
2. Read the **Binds** tab to see the shared key roles, then open your class tab and spec column. Dark rows show the base key; lighter rows below show `Shift`.
3. For macros, open the matching **Nem Macros** workbook, check your class tab and **Shared Macros**, and copy the macro text from column B into WoW's `/macro` window.

### PvE layout notes

- `F10` through `F12` hold a health potion, combat potion, and flask; `Shift` on those keys holds Emergency Soul Link, weapon oil, and food. Swap the sample items, racial (`Ctrl+R`), and trinket (`Ctrl+T`) for your own.
- Macros marked **PvE Smart** try your living hostile focus first. Without one, they use `/targetenemy`, cast the spell, and try to restore your previous target (which can clear focus).

### Coverage and status

- Rogue and Hunter are maintained by hand and played every season.
- All 40 PvE and PvP specs were audited offline against live Mythic+, raid, and Solo Shuffle data (`u.gg`, `murlok.io`, Wago spell tables) on 2026-12-15 for patch 12.1.7. In-game testing across non-Rogue/Hunter classes is incomplete; corrections from class mains are welcome via [Issues](https://github.com/Nemreaper/Nem-WoW-Keybinds/issues).

## More Nem projects

**WoW Addons** ([Nem's Nexus Discord](https://discord.gg/jCp23AmQ6P)):
- [Nem: DPS Alerts](https://github.com/Nemreaper/NemDpsAlerts) · [Nem: Tank Alerts](https://github.com/Nemreaper/NemTankAlerts) · [Nem: Healer Alerts](https://github.com/Nemreaper/NemHealerAlerts) · [Nem: Pet Alerts](https://github.com/Nemreaper/NemPetAlerts) · [Nem: UI Swap](https://github.com/Nemreaper/NemUISwap)

**WoW Tools & Guides:**
- [Nem WoW Keybinds](https://github.com/Nemreaper/Nem-WoW-Keybinds) · [Nem Sim Coach](https://github.com/Nemreaper/Nem-Sim-Coach) · [Nem PvP Coach](https://github.com/Nemreaper/Nem-PvP-Coach) · [Nem: Blitz Caller](https://github.com/Nemreaper/Nem-Blitz-Caller)

**Editor Themes & Orca Plugins:**
- [Nem Obsidian for Orca](https://github.com/Nemreaper/Nem-Obsidian-Orca) · [Nem Obsidian for VS Code](https://github.com/Nemreaper/Nem-Obsidian-VSCode) · [Nem Voice for Orca](https://github.com/Nemreaper/Nem-Orca-Voice-Plugin)
