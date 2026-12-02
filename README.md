<div align="center">

# MEMORIES OF MARS: REBORN

**The survival game the servers left behind, playable again.**

[![Download](https://img.shields.io/badge/Download-MoMReborn--Setup.exe-f59a2e?style=for-the-badge&logo=windows&logoColor=white)](../../releases/latest)
&nbsp;
![Platform](https://img.shields.io/badge/Windows-10%20%7C%2011-1d2327?style=for-the-badge)
&nbsp;
![Steam](https://img.shields.io/badge/Needs-Steam%20copy%20of%20the%20game-1d2327?style=for-the-badge&logo=steam&logoColor=white)

<img src="images/menu.png" alt="The Reborn main menu" width="860">

</div>

---

Memories of Mars lost its official servers in June 2024, taking multiplayer, the menu's online features and the Steam
achievements with them. **Reborn** puts them back: everything runs on your own PC, and your friends can drop into your world.

## Features

| | |
|---|---|
| **Single player** | Press **SINGLE PLAYER** on the main menu: straight into your world, even if you press it the moment the menu appears. |
| **Play with friends** | Invite a friend from inside your world with the Steam overlay (**Shift+Tab**, friends list, **Invite to game**). Or join a friend's world from **PLAY ONLINE**. |
| **Host your own world** | **HOST** in the server browser loads your save, or starts a new world. **SERVER SETTINGS** on the main menu sets the difficulty, enemy damage, PvP events, day and night length, Flops from enemies, enemy respawn, meteors and a multiplier for every resource, with boxes for your own numbers. A **status box** shows whether your world is online, starting or offline. |
| **Port check** | **PORT CHECK** on the main menu finds out why friends can't reach you (a program using the port, Windows Firewall, your router) and tells you how to fix it. |
| **Your saves** | The world and every player's character are saved on the host's PC. Start the game again and carry on. The last 6 good copies of the save files are kept, and a damaged file is put back when the world starts. |
| **Achievements** | Unlocks are saved and written to Steam again. Works in your own world too (v1.1.0 fixed the world server never counting stats). |
| **Plugins** | Small add-ons that ship with Reborn, each with an on/off switch in the new **PLUGINS** screen on the Esc menu: a **minimap** (top right, turns with you, shows your pins and alliance mates), **map pins and alliance mates on the compass**, **map zoom up to 32x**, a **detailed map** with terrain shading and **resource dots**, a different colour for each kind of resource. Changes apply the next time the game starts. |
| **Built into the game** | REBORN is in the title logo and the mod version sits in the corner of the main menu. No overlay, no extra window, works in fullscreen at any resolution. |
| **Updates itself** | Checks this page when the game starts and installs new versions. |
| **Fully reversible** | Run the setup again and press **Uninstall** to put the game back exactly as it was. |

## Install

1. Install **Memories of Mars** from Steam.
2. Download **[MoMReborn-Setup.exe](../../releases/latest)** and run it. It finds your game by itself.
3. Press **Play** in Steam. That's it.

Your friends do the same, then you can play together.

> **First start:** Reborn downloads the game's dedicated server from Valve (about 800 MB) before the game opens, with a progress window. Only the person hosting needs it.

## Playing with friends

1. **Host:** press **HOST** in PLAY ONLINE. Your save loads, or a new world starts. Once it is up, Reborn opens the ports on your router and tells Steam you're hosting. The status box on the main menu says **ONLINE**.
2. **Invite someone:** load into your world, press **Shift+Tab** to open the Steam overlay, open your friends list and choose **Invite to game** next to a friend. They get a Steam invite; accepting it starts their game and joins your world.
3. **Join someone:** a friend who is hosting shows up as **`<friend name>'s world`** in PLAY ONLINE. Select it and press **JOIN**. JOIN is only for your friends' worlds; HOST is for your own.
4. **Continue later:** the host starts the game again (the world loads from their PC); friends join the same way and get their characters back.
   Your friend can't continue your world when you're offline: your PC is the server.

### Host settings

Press **SERVER SETTINGS** on the main menu. Type your own numbers in the boxes and press **APPLY**: your world restarts once (only when nobody is in it).

| Setting | What it does |
|---|---|
| **Difficulty** | Easy, Normal or Hard: how tough the creatures are. |
| **Enemy damage** | Default (follows the difficulty), x0.5, x1, x1.5, x2, x3 or x5. |
| **PvP event starts every (min)** | How often a new PvP event starts. |
| **PvP event lasts (min)** | How long an event stays up when nobody uses its terminal. |
| **Daytime (min)** / **Nighttime (min)** | How long day and night last, in real minutes. Set them separately: short nights, long days. |
| **Flops from enemies (x)** | Multiple of the game's own: 2 is double, 0.5 is half, 0 is none. |
| **Enemy respawn every (min)** | How often the world refills its enemies, from 3 to 300. |
| **Meteor shower (min)** | One number, a range like 5-10, or 0 for no meteors. |
| **Resource multipliers (x)** | One row per resource (21: Acid, Aluminium, Biomass, Carbon Fiber, Copper, Deuterium, Elektron, Explosive Compound, Explosive Residues, High-Carbon Steel, Iron, Iron Ore, Magnesium, Magnesium Ore, Nitrate, Plant Parts, Power Core, Scrap Metal, Silicon, Titanium, Titanium Ore). How much you get from mining, pickups, enemies and dismantling: 2 is double, 0.5 is half, 0 is none. They are on pages 1 to 3: press **NEXT PAGE**. |

Everyone needs Reborn installed.

## How it works

Reborn starts a small local replacement for the game's dead online service, runs the publisher's own free dedicated server
on your PC, and edits a few of the game's files so the menu says what it should. Steam friends who are playing Reborn
find each other through Steam, so there is nothing to configure.

<details>
<summary><b>What exactly does the installer change?</b></summary>

- Swaps Steam's `Launch_Game.exe` for the Reborn launcher (the original is kept as `Launch_Game.original.exe`).
- Adds a patch pak next to the game's own pak (`pakchunk0-WindowsNoEditor_reborn_P.pak`) with the changed menu files, built on your PC from your own copy of the game.
- Patches 2 bytes of `MemoriesOfMars.exe` so the game accepts that unsigned pak (the original is kept as `MemoriesOfMars.exe.reborn-original`).
- Adds one line to the game's user `Engine.ini` so it talks to the local service.
- Only while at least one plugin that runs code in the game is switched on: copies `dwmapi.dll` and a `ue4ss` folder ([UE4SS](https://github.com/UE4SS-RE/RE-UE4SS), MIT licence) next to `MemoriesOfMars.exe` so the plugins can run. With those plugins off, or after uninstalling, they are removed again. Some antivirus tools dislike a `dwmapi.dll` next to a game; that is the reason.

Uninstalling reverses every one of these. The game's own pak is never modified. No game files are included in this download.
</details>

<details>
<summary><b>Where are my saves?</b></summary>

`%LOCALAPPDATA%\MemoriesOfMarsReborn\server\Game\Saved\DB\Serverreborn_world_01` on the host's PC. Copy that folder (with the game closed) to back it up.
</details>

## Troubleshooting

<details>
<summary><b>My friends can't join my world</b></summary>

Press **PORT CHECK** on the main menu: it tells you what is wrong. Your router has to let them in. Reborn asks it to open the ports automatically (UPnP). If your router doesn't allow that,
forward **UDP 7777** and **UDP 15000** to your PC in the router settings.
</details>

<details>
<summary><b>The game crashed</b></summary>

Reborn saves one zip with the crash details, the logs and your save files in `%LOCALAPPDATA%\MemoriesOfMarsReborn\crash-reports` and shows where it is. Send that file when you report the problem.
</details>

<details>
<summary><b>The game won't start after a Steam update</b></summary>

Start it again: Reborn repairs its changes on launch. If it still fails, run **MoMReborn-Setup.exe** once more.
</details>

<details>
<summary><b>There's no sound</b></summary>

Check that "Memories of Mars" isn't muted in the Windows volume mixer.
</details>

<details>
<summary><b>Where are the logs?</b></summary>

`%LOCALAPPDATA%\MemoriesOfMarsReborn`
</details>

## What's new

**1.2.1 (final update)** — **Resource multipliers**: SERVER SETTINGS now has one multiplier per resource (21 of them), applied to mining, pickups, enemy loot and dismantling. The settings screen has pages (**NEXT PAGE**). Borderless fullscreen by default (exclusive fullscreen froze the game for up to a second on display changes). **This is the last feature update of Reborn: from now on only bug fixes.**

**1.2.0** — The host runs the world. **SERVER SETTINGS** (difficulty, enemy damage, PvP event interval and length, separate day and night length, Flops from enemies, enemy respawn, meteors), a **HOST** button, a live **server status box**, a **PORT CHECK** button, no more daily shutdown at 12:00 and 00:00 UTC, resource map colours for 13 kinds of resource, smoother play (lighter plugins, 60 FPS cap), safer saves (the world server shuts down by itself, backups, repair) and a crash report zip. Invite rows are gone from the server browser: invite from inside your world with the Steam overlay.

**1.1.1** — Skin terminals work (the world server no longer says it is private). Achievements and stats work on every start.

**1.1.0** — Plugins: minimap, compass markers, map zoom, detailed map with resource dots. Achievements and stats work in your own world, and Flops events start with one player.

**1.0.1** — Players now show under their own Steam name in the player list (before, everyone appeared with the host's or your own name).

**1.0.0** — First release: single player, friends' worlds and invites inside the game's own server list, achievements, REBORN built into the menu, auto-update.

---

<sub>Reborn is an unofficial fan project and is not affiliated with Limbic Entertainment or 505 Games. Memories of Mars is their game; you need to own it on Steam.</sub>
