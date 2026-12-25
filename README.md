# Nem WoW Keybinds

Consistent PvE and PvP keybind layouts, universal macros, and ready-to-import **Myslot** profiles for all 13 World of Warcraft classes and 40 specs (Retail Midnight **12.1.7**, including Devourer Demon Hunter).

[Download latest release (ZIP)](https://github.com/Nemreaper/Nem-WoW-Keybinds/releases/latest) · [Download PvE keybinds](https://raw.githubusercontent.com/Nemreaper/Nem-WoW-Keybinds/main/Nem%20Keybinds%20-%20PvE.xlsx) · [Download PvP keybinds](https://raw.githubusercontent.com/Nemreaper/Nem-WoW-Keybinds/main/Nem%20Keybinds%20-%20PvP.xlsx) · [Browse Myslot imports](Myslot-Imports) · [Browse spec screenshots](SCREENSHOTS.md) · [Nem's Nexus Discord](https://discord.gg/jCp23AmQ6P)

![Nem WoW Keybinds cover showing the PvE and PvP keybind workbooks](images/cover.png)

*Every class shares one unified keybind skeleton so interrupts, defensives, movement, crowd control, burst cooldowns, and utility stay on the same muscle-memory keys across all 40 specs.*

<details>
<summary>In-game action bar examples (Hunter, Mage, Rogue &amp; Warrior — PvE &amp; PvP)</summary>

![Beast Mastery Hunter PvE action bars using the Nem WoW Keybinds layout](images/Beast-Mastery-Hunter-PvE.jpg)

*Beast Mastery Hunter (PvE) showing the shared bar skeleton: `1`–`4` core attacks, `Shift+1`–`Shift+4` burst, `Q`/`E`/`R` cleave/execute/kick, `T`/`G`/`V` defensives, `F`/`C`/`Z`/`X` CC and mobility, and right-bar utility macros.*

![Frost Mage PvE action bars using the Nem WoW Keybinds layout](images/Frost-Mage-PvE.jpg)

*Frost Mage (PvE) using the same muscle-memory key placements across every bar slot.*

![Subtlety Rogue PvP action bars using the Nem WoW Keybinds layout](images/Subtlety-Rogue-PvP.jpg)

*Subtlety Rogue (PvP) with arena focus kicks, CC, and mobility mapped to the same core keys.*

![Arms Warrior PvP action bars using the Nem WoW Keybinds layout](images/Arms-Warrior-PvP.jpg)

*Arms Warrior (PvP) following the same cross-class skeleton for defensives, bursts, and PvP utility.*

</details>

[Browse all spec screenshots](SCREENSHOTS.md) — 50 PvE and PvP in-game action bar screenshots across 8 classes (Druid, Hunter, Mage, Paladin, Priest, Rogue, Warlock, and Warrior). Because Hunter and Rogue are the two actively played Retail classes, community screenshots for Death Knight, Demon Hunter, Evoker, Monk, and Shaman are welcome via [GitHub Issues](https://github.com/Nemreaper/Nem-WoW-Keybinds/issues) or [Nem's Nexus Discord](https://discord.gg/jCp23AmQ6P).

## What is included

Download the complete bundle from the [latest GitHub release](https://github.com/Nemreaper/Nem-WoW-Keybinds/releases/latest) (including `Nem-WoW-Keybinds-v2.0.11-Myslot-Imports.zip` and all four workbooks), or open any individual file below.

| File / Folder | Contents |
|---|---|
| [Nem Keybinds - PvE.xlsx](Nem%20Keybinds%20-%20PvE.xlsx) | Dungeon and raid keybind layouts for all 40 specs, Binds overview, and 174 quick-reference macros. |
| [Nem Macros - PvE.xlsx](Nem%20Macros%20-%20PvE.xlsx) | Full PvE macro set with 417 entries across 13 class tabs and Shared Macros. |
| [Nem Keybinds - PvP.xlsx](Nem%20Keybinds%20-%20PvP.xlsx) | PvP keybind layouts for all 40 specs, Binds overview, and 111 quick-reference macros. |
| [Nem Macros - PvP.xlsx](Nem%20Macros%20-%20PvP.xlsx) | Full PvP macro set with 460 entries across 13 class tabs and Shared Macros. |
| [Myslot-Imports/PvE/](Myslot-Imports/PvE) | 40 ready-to-import PvE Myslot profiles (one `.txt` per spec across all 13 classes). |
| [Myslot-Imports/PvP/](Myslot-Imports/PvP) | 40 ready-to-import PvP Myslot profiles (one `.txt` per spec across all 13 classes). |

## How to import with Myslot

1. **Install Myslot:** Install the **Myslot** addon (from CurseForge or your addon manager) and log into the character and specialization you want to set up.
2. **Back up your current bars and macros first:** Type `/myslot` in-game, click **Export**, and save your current profile string somewhere safe. Myslot clears empty slots on enabled action bars during import, so protect any unrelated bars in Myslot's import options and make sure you have free space in your General and Character macro tabs (each class stays within WoW's 30 Character macro limit per mode).
3. **Grab your spec's `.txt` file:** Either browse [Myslot-Imports/PvE/](Myslot-Imports/PvE) or [Myslot-Imports/PvP/](Myslot-Imports/PvP) in this repository and open your spec's `.txt` file, or download `Nem-WoW-Keybinds-v2.0.11-Myslot-Imports.zip` from the [GitHub Releases](https://github.com/Nemreaper/Nem-WoW-Keybinds/releases/latest) page and extract it.
4. **Paste and import:** Copy the entire text of your spec's `.txt` file, open `/myslot` in-game, paste it into the text box, and click **Import**.
5. **Review your bars, keybinds, and macros:** Verify your action bars, class macros, and keybinds, then swap in your own consumables, racial, and trinkets.

### Important import notes

- **`Shift+Y` (`zLeave`):** 11 classes (68 profiles) bind `Shift+Y` to `zLeave`, which runs `C_PartyInfo.LeaveParty(2)` and `C_PartyInfo.DelveTeleportOut()` for a one-key exit from dungeons, arenas, or delves (Shaman and Warlock opt into `Y`/`Shift+Y` buff/utility overflow instead). Rebind or remove `Shift+Y` if you do not want a quick-leave hotkey.
- **Upgrading existing installs (Character macros / Warlock `Alt+B`):** On **Death Knight, Druid, Monk, Paladin, Shaman, and Warlock**, clear old Character macros before re-importing so renamed/new Character macros stay within WoW's 30-slot Character pool and do not spill into General; on **Warrior, Demon Hunter, and Evoker** (as well as Monk), delete legacy Character `Remove` (and legacy Global `Remove` / `Res`) so Myslot binds Global `Remove 1` / `Remove 2` cleanly. On Warlock, `Demon` (`B`) uses `Alt+B` for `Summon Sayaad`; unbind `Alt+B` from Friendly Nameplates (`FRIENDNAMEPLATES`) if bound so `[mod:alt]Summon Sayaad` fires cleanly.
- **Consumables, Arena 1–3 macros, racials, and trinkets:** In **PvE** profiles, `F10` through `F12` hold a health potion, combat potion, and flask, and `Shift+F10` through `Shift+F12` hold Emergency Soul Link, weapon oil, and food (replace the sample items with your own). In **PvP** profiles, `F10` through `Shift+F12` (slots `31–36`) hold Arena 1–3 interrupt and CC macros instead. Replace the sample racial (`Ctrl+R`) and trinket (`Ctrl+T`) with your own in both modes.
- **Switching between PvE and PvP:** Import the profile that matches the mode you are playing. PvE and PvP keep nearly identical core keybind placement while tailoring targeting macros, interrupts, and utility to each mode.

## Browse Myslot profiles by class

| Class | PvE Profiles | PvP Profiles |
|---|---|---|
| Death Knight | [PvE/Death-Knight](Myslot-Imports/PvE/Death-Knight) | [PvP/Death-Knight](Myslot-Imports/PvP/Death-Knight) |
| Demon Hunter | [PvE/Demon-Hunter](Myslot-Imports/PvE/Demon-Hunter) | [PvP/Demon-Hunter](Myslot-Imports/PvP/Demon-Hunter) |
| Druid | [PvE/Druid](Myslot-Imports/PvE/Druid) | [PvP/Druid](Myslot-Imports/PvP/Druid) |
| Evoker | [PvE/Evoker](Myslot-Imports/PvE/Evoker) | [PvP/Evoker](Myslot-Imports/PvP/Evoker) |
| Hunter | [PvE/Hunter](Myslot-Imports/PvE/Hunter) | [PvP/Hunter](Myslot-Imports/PvP/Hunter) |
| Mage | [PvE/Mage](Myslot-Imports/PvE/Mage) | [PvP/Mage](Myslot-Imports/PvP/Mage) |
| Monk | [PvE/Monk](Myslot-Imports/PvE/Monk) | [PvP/Monk](Myslot-Imports/PvP/Monk) |
| Paladin | [PvE/Paladin](Myslot-Imports/PvE/Paladin) | [PvP/Paladin](Myslot-Imports/PvP/Paladin) |
| Priest | [PvE/Priest](Myslot-Imports/PvE/Priest) | [PvP/Priest](Myslot-Imports/PvP/Priest) |
| Rogue | [PvE/Rogue](Myslot-Imports/PvE/Rogue) | [PvP/Rogue](Myslot-Imports/PvP/Rogue) |
| Shaman | [PvE/Shaman](Myslot-Imports/PvE/Shaman) | [PvP/Shaman](Myslot-Imports/PvP/Shaman) |
| Warlock | [PvE/Warlock](Myslot-Imports/PvE/Warlock) | [PvP/Warlock](Myslot-Imports/PvP/Warlock) |
| Warrior | [PvE/Warrior](Myslot-Imports/PvE/Warrior) | [PvP/Warrior](Myslot-Imports/PvP/Warrior) |

## Using the spreadsheets

1. Open [Nem Keybinds - PvE.xlsx](Nem%20Keybinds%20-%20PvE.xlsx) or [Nem Keybinds - PvP.xlsx](Nem%20Keybinds%20-%20PvP.xlsx) in Excel or a compatible spreadsheet viewer.
2. Read the **Binds** tab to see the shared key roles, then open your class tab and spec column. Dark rows show the base key; lighter rows below show `Shift`.
3. For manual macro setup or customization, open the matching **Nem Macros** workbook, check your class tab and **Shared Macros**, and copy the macro text from column B into WoW's `/macro` window.

### PvE macro notes

- Macros marked **PvE Smart** try your living hostile focus first. Without one, they use `/targetenemy`, cast the spell, and attempt to restore your previous target (which can clear focus).
- All burst slots (`Shift+1` through `Shift+4`) use standardized `Burst 1`–`Burst N` macros, and macros include explicit tooltips and baseline fallbacks so action bars avoid dead `?` icons across specs and talent choices.

## Coverage and status

- Rogue and Hunter are maintained by hand and played every season.
- All 40 PvE and PvP specs were audited against live Mythic+, raid, and Solo Shuffle data (`u.gg`, `murlok.io`, and Wago spell tables) for Retail Midnight patch **12.1.7**. In-game testing across non-Rogue/Hunter classes is ongoing; corrections from class mains are welcome via [GitHub Issues](https://github.com/Nemreaper/Nem-WoW-Keybinds/issues) or [Nem's Nexus Discord](https://discord.gg/jCp23AmQ6P).

## More Nem projects

**WoW Addons** ([Nem's Nexus Discord](https://discord.gg/jCp23AmQ6P)):
- [Nem: DPS Alerts](https://github.com/Nemreaper/NemDpsAlerts) · [Nem: Tank Alerts](https://github.com/Nemreaper/NemTankAlerts) · [Nem: Healer Alerts](https://github.com/Nemreaper/NemHealerAlerts) · [Nem: Pet Alerts](https://github.com/Nemreaper/NemPetAlerts) · [Nem: UI Swap](https://github.com/Nemreaper/NemUISwap)

**WoW Tools & Guides:**
- [Nem WoW Keybinds](https://github.com/Nemreaper/Nem-WoW-Keybinds) · [Nem WoW Forever Keybinds](https://github.com/Nemreaper/Nem-WoW-Forever-Keybinds) · [Nem Sim Coach](https://github.com/Nemreaper/Nem-Sim-Coach) · [Nem PvP Coach](https://github.com/Nemreaper/Nem-PvP-Coach) · [Nem: Blitz Caller](https://github.com/Nemreaper/Nem-Blitz-Caller)

**Editor Themes & Orca Plugins:**
- [Nem Obsidian for Orca](https://github.com/Nemreaper/Nem-Obsidian-Orca) · [Nem Obsidian for VS Code](https://github.com/Nemreaper/Nem-Obsidian-VSCode) · [Nem Voice for Orca](https://github.com/Nemreaper/Nem-Orca-Voice-Plugin)
