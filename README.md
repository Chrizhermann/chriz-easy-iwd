# Chriz Easy IWD

A one-click Windows installer and launcher for ChrizFader's curated **Icewind Dale: Enhanced Edition** setup (**160 default components across 39 install runs and 38 mods**, with **18 recruitable companions** in app `v0.1.52` / collection `0.1.57`).

- **Player Guide & Downloads:** **[bg.chrizfader.org/iwd](https://bg.chrizfader.org/iwd)**
- **Rules & Balance Changes:** **[bg.chrizfader.org/rules#iwd](https://bg.chrizfader.org/rules#iwd)**
- **Download Installer:** **[Latest Release](https://github.com/Chrizhermann/chriz-easy-iwd/releases/latest)**

---

## Part 1: For Players

<p align="center">
  <img src="docs/images/ceiwd-install.png" alt="Chriz Easy IWD Kuldahar theme install screen" width="85%" />
</p>

Chriz Easy IWD copies your own clean **Icewind Dale: Enhanced Edition** into a new folder and downloads, verifies, and installs every selected mod from its official source in tested order. Your original game and saves remain untouched.

### What You Need

- **64-bit Windows 10 or 11** and an internet connection during installation.
- **Icewind Dale: Enhanced Edition 2.7.3.0**, ideally clean and unmodded. Tested with the English Steam version; other usable Windows copies install as **Less tested**, and a game that looks modded asks once before anything is copied. Mods install in English.
- **About 8–9 GB of free space** (the modded copy takes ~4–5 GB, downloaded mods ~2 GB, ~9 GB preflight estimate) on **NTFS, exFAT, or FAT32** drives.

### Quick Install Guide

1. **Download and open Chriz Easy IWD** from [bg.chrizfader.org/iwd](https://bg.chrizfader.org/iwd) or [Latest Release](https://github.com/Chrizhermann/chriz-easy-iwd/releases/latest). Close the game and any save editors first.
2. **Confirm source & destination:** Check the detected game folder (or use **Change source**), pick an **Install name**, and choose a new, empty **Install location** separate from your game, Steam library, and download cache.
3. **Recommended or Customize:** Keep the recommended setup, or choose **Customize** to pick an interface, add quests, or review optional components (manual-mod pauses are for experienced modders).
4. **Click Install Chriz Easy IWD:** Keep the computer awake. Need a break? Choose **Pause after current mod** and resume later from **My installs**.
5. **Click Play Chriz Easy IWD:** The modded copy uses its own isolated profile in Documents so its saves stay separate from your original game.

### Installation help

- For **external drives**, open **My installs** and choose **Delete / remove installation…**. For a disconnected drive, **Remove from list** keeps your files and saves. To delete the installation folder, reconnect the drive first and check the path before confirming.
- Save **diagnostics** as a ZIP in Downloads or another writable folder outside the campaign. Review the contents before sharing.

### Gameplay Highlights & App Features

- **Smarter fights & campaign overhaul:** **Sword Coast Stratagems** improves enemy tactics, potion use, elementals, and spells (adding 9 arcane and 6 divine spells). **Chriz IWD Encounters** (`v0.3.7`) fixes missed casters, repairs *Hold Person* & *Hold Animal* paralysis saves (and adds standalone current-save hotpatch `125`), prepares priests on sight (Core+), overhauls Chapters 2–6 (trimmed filler, 3-layer caster-cluster balance, Upper Dorn's Deep first-bridge 3-commander Drow ambush, full Chapter 1–6 XP parity, stretched Kresselack waves, repaired Terikan/Tarnsen/Ginafae scripts & quest kill counters, calibrated Chapter 2 Yxunomei overhaul replacing infinite PFMW/Stoneskin/Animate Dead loops, Severed Hand/Giant/Wyrm upgrades, elite squads, six apex encounters, calibrated elite stats & undroppable squad gear, 0% Bombardier Beetles), and upgrades twelve bosses (from the Kuldahar orog raid to **Belhifet**, keeping his original `BELHIFET` appearance). All creatures have maximum HP, and spells from high-level casters are harder to save against.
- **18 companions, party AI & dialogue:** NPCs by The Artisan, Arvendor, and Lava with **Crossmod Banter Pack** (crash-guarded to living partners in the same area; Arszyk's Wonderful Decay is a beta for new installs). **Chriz IWD Party Dialog** lets living party members in the area speak for class, kit, and race checks in world/quest dialogue. **Chriz IWD Party AI** (`v0.1.0`, on by default) restores BG-style Advanced AI and fixes player scripts so idle AI actions never interrupt manual commands or Shamanic Dance.
- **Characters, spells & Round Clock:** **Round Clock** tracks travel, rest, and time jumps toward cooldowns and Contingency checks and enables Stealth clicks while paused. Un-nerfed progressions, max HP per level, true grandmastery, **Classic Grouped Weapon Proficiencies** (`Chriz BG Modpack 702` — 9 classic weapon groups: Large Swords, Curved Blades, Small Swords, Blunt Weapons, Spiked Weapons, Axes, Polearms, Bows, Missile Weapons; 4 fighting styles unchanged), open kit races, dual/multi backstabs, Klatu armor thieving, reader-level scrolls, no XP cap, innate sequencers, BG-style Insect Plague/Dispel/Minor Spell Deflection rules (with all **Fire Shield, Frost Shield, Salamander, shapeshifted Salamander, and Elemental Transformation** auras blocking and dispersing *Summon Insects*, *Insect Plague*, and *Creeping Doom* via **BG Rebalance** `v0.8.23` component `303`, plus component `304` isolating AoE/Scorcher ranged on-hit riders), wider wizard scroll availability, RAW spell-scroll scribing, **Fast Traps** (~1 s interval), **Merchant Vigilance, Store Stealing & Fence Economy** (6-tier immersive word readout + live *Show Exact Steal Numbers* toggle), **Container QoL** (`Store All`, auto-identify, direct scroll scribing & potion use inside bags), and optional **Once-per-spell scribing XP** (`710`) via **Chriz BG Modpack** (`v0.2.0-alpha.43`, components `470`, `690`, `701`, `702`, `709`, and optional `710`), and unidentified potions.
- **Quality of life & visuals:** **Bubb's Spell Menu Extended**, **BuffBot** (`F11`, `v1.19.0` with scrolls, wands, familiar targets, temporary *Auto-Pause: Spell Cast* suppression during buff runs, multiplayer guest preset persistence & zero idle hook overhead), **Chriz Overhead Text** (keeps spoken lines stacked above Tab nameplates and HP Over Head), **EEex** (Left-Shift spell overview, grey empty containers, cooldown timers, UI scaling), **In-game Quality of Life** (`Options -> EEex -> Quality of Life`: live Out-of-Combat Movement & Casting Speed, Fast Trap Detection, and Unpaused Inventory toggles — also patchable onto existing installs via **Updates -> In-game Quality of Life**), **Icewind Dale Graphical Overhaul**, **Hidden Gameplay Options**, bottomless bags/unlimited stacks, 15-minute rotating autosaves, dialogue pause, and **high-FPS frame pacing** (automatic Infinity UI++ HUD frame throttle `705` when selected, zero idle Quick Loot scans, and `EEex Options` crash/translation fixes).
- **Optional in Customize:** **Lefreut's Enhanced UI** or **Infinity UI++**; 8 **Lava** quest mods (incl. *Will of the Wisps*); **Heart of Winter & Trials of the Luremaster** expansion overhaul (`500`); **Marketh's Ring** (off by default due to a quest vanish risk); extra Tweaks/SCS/Banter/HGO picks; and **EEex Remote Console**.
- **Multiplayer, Object Pool & built-in updater:** **Chriz Multiplayer Fix** (`v0.1.0`) stops random lobby-exit crashes and adds a **Copy** button on the Load screen for SP/MP saves. **Chriz Object Pool** (`v0.1.0`) eliminates the 32,768-object session crash in long runs (and installs onto existing `0.1.1`–`0.1.25` games via one-click **Updates → Hotpatch**).
- **Saved mod choices & built-in updater:** Inside **Customize → Saved mod choices**, copy all choices and manual-mod pauses from an existing installation in one click, or export/import a portable JSON file (zero local paths; untouched options adopt newer defaults automatically). Existing installs also offer **Export mod choices…** inside the collapsed **Installed mods** drawer. Separate copy on NTFS/exFAT/FAT32; exact SHA-256 verification and guided prompts on changed downloads or failed steps; **Pause & resume** via **My installs**; **Updates → Hotpatch** (save-compatible campaign fixes & banter guard), **Updates → In-game Quality of Life** (live EEex QoL tab for existing installs), **Updates → BuffBot** (with backup and **Undo**), **Update Chriz Easy IWD app**, optional **Manual mods**, and optional **BG Radar Overlay**.

---

## Part 2: Mod List, Limitations, Source & License

### Mods & Credits

Mod credit belongs to the original authors. Chriz Easy IWD does not supply the game or redistribute mod archives.

<details>
<summary><strong>Full Mod List & Credits (38 recommended + 11 optional mods)</strong></summary>

| Mod | Author | Version | Recommended setup |
| --- | --- | --- | --- |
| Enhanced Edition Fixpack | Gibberlings3 | Beta 2 | yes |
| EEex | Bubb | 1.3.1 | yes |
| Bubb's Spell Menu Extended | Bubb | 5.2 | yes |
| Icewind Dale Graphical Overhaul | Weigo (Spellhold Studios) | 1.1 + fixes (fda64de) | yes |
| Unfinished Business for Icewind Dale | Gibberlings3 | 13 | yes |
| Minerva | The Artisan | 1.1 | yes |
| Karihi | The Artisan | 1.02 | yes |
| Athanasios | The Artisan | 1.0 (035784e) | yes |
| Guldruk | The Artisan | 1522ddb | yes |
| Nirik | The Artisan | 2a1e9a9 | yes |
| Cassia | Arvendor | 1.05 beta (8f9af4c) | yes |
| Bethany | Lava | 1.03 | yes |
| Dendjelion | Lava | 2.1 | yes |
| Dusky | Lava | 2.5 | yes |
| Hommet | Lava | 1.2 | yes |
| Ina | Lava | 2.5 | yes |
| L'anna | Lava | 1.8 | yes |
| Oak-Maw | Lava | 3.3 | yes |
| Orra | Lava | 2.7 | yes |
| T'viy | Lava | 2.4 | yes |
| Urchin | Lava | 2.5 | yes |
| Vito | Lava | 1.1 | yes |
| Arszyk's Wonderful Decay | Lava | BETA1.4 | yes |
| Icewind Dale Crossmod Banter Pack | The Artisan, Arvendor, Kulyok, Lava | 5 | yes |
| The Tweaks Anthology | Gibberlings3 (CamDawg et al.) | 18 + fixes (7649ced) | yes |
| Sword Coast Stratagems | DavidW | 35.21 | yes |
| Chriz IWD Encounters | ChrizFader | 0.3.7 | yes |
| Chriz Multiplayer Fix | ChrizFader | 0.1.0 | yes |
| Chriz Object Pool | ChrizFader | 0.1.0 | yes |
| Chriz Summon Formations | ChrizFader | 0.1.0 | yes |
| Chriz BG Modpack | ChrizFader | 0.2.0-alpha.43 | yes |
| Hidden Gameplay Options | argent77 | 5.2 | yes |
| Klatu Tweaks and Fixes | Klatu (The Gate Project) | 1.7.4 | yes |
| BuffBot | ChrizFader | 1.19.0 | yes |
| Chriz Overhead Text | ChrizFader | 0.1.0 | yes |
| Chriz IWD Party Dialog | ChrizFader | 0.2.0 | yes |
| Chriz IWD Party AI | ChrizFader | 0.1.0 | yes |
| BG Rebalance | ChrizFader | 0.8.23 | yes |
| Lefreut's Enhanced UI for IWD:EE | lefreut; IWD:EE port by r-e-d | 2.0 | optional |
| Infinity UI++ | Pecca | 1.31 | optional |
| Will of the Wisps | Lava | 3.6 | optional |
| Below & Below Inn | Lava | 3.1 | optional |
| Night of the Blinking Dead | Lava | 3.1 | optional |
| Snowytoes Hamlet | Lava | 1.7.1 | optional |
| Tale of Our Lady Dreamless | Lava | 2.7 | optional |
| Terror of the Skineater | Lava | 2.6 | optional |
| The Rediscovery of Kuldahar | Lava | 2.6.1 | optional |
| The War of Bloom and Rot | Lava | 1.3 | optional |
| EEex Remote Console | ChrizFader | 0.2.1 | optional |

</details>

The BG Radar Overlay is by tapahob. Fonts and other third-party notices ship with the app.

### Known Limitations

- **Early release:** Not every combination of optional choices in **Customize** has been playtested.
- **Game source:** Only the English Steam version of IWD:EE `2.7.3.0` is tested; other copies install as **Less tested**.
- **Windows unknown-publisher prompt:** The setup carries a verified Tauri/Minisign updater signature but no Windows Authenticode signature. Download only from **[bg.chrizfader.org/iwd](https://bg.chrizfader.org/iwd)** or this repository's **[Releases](https://github.com/Chrizhermann/chriz-easy-iwd/releases)** and compare the published SHA-256 checksum (`SHA256SUMS`).
- **Installer checksum** for `Chriz.Easy.IWD_0.1.52_x64-setup.exe` (7,359,518 bytes) is `3f35088392eaa97194e6e078909682ce41cd4e15d3a71b662ed9b98c04e245bd`.
- **Upstream mods:** Mods install as their authors released them.

### Help & Links

- **Player Guide, Troubleshooting & Downloads:** [bg.chrizfader.org/iwd](https://bg.chrizfader.org/iwd) · [Troubleshooting & Backup Guide](https://github.com/Chrizhermann/chriz-bg-collection/blob/main/docs/troubleshooting.md)
- **Questions & Bug Reports:** [ChrizFader's Discord](https://discord.gg/RtXjRzy68k) or [GitHub Issues](https://github.com/Chrizhermann/chriz-easy-iwd/issues). In the app, **Feedback** and **Report this problem** prepare a clean report, and **Export diagnostics** collects logs (with Windows user and PC names redacted).
- **Source Code:** [`Chrizhermann/chriz-bg-collection`](https://github.com/Chrizhermann/chriz-bg-collection) (shared with Chriz Easy BG) — see the [Windows build guide](https://github.com/Chrizhermann/chriz-bg-collection/blob/main/docs/BUILDING.md).

### License

The documentation and files in this repository — as well as Chriz Easy IWD's own installer, engine, and recipe tooling in [`chriz-bg-collection`](https://github.com/Chrizhermann/chriz-bg-collection) — are licensed under the **MIT License** (see [LICENSE](LICENSE)).

Third-party mods retain their original authors' rights and licenses and are **not** redistributed. Bundled app dependencies and fonts retain their respective terms; see [`THIRD_PARTY_NOTICES.md`](https://github.com/Chrizhermann/chriz-bg-collection/blob/main/THIRD_PARTY_NOTICES.md).
