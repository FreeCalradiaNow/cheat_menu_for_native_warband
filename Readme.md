# **Mount & Blade: Warband – Native Cheat Menu** (Linux & Python 3 Build)

A lightweight, self-contained **Cheat Menu mod for Mount & Blade: Warband** (Native 1.174), built and compiled natively on Debian Linux using Python 3. Designed to work seamlessly across **Steam Linux Runtime**, **Proton**, **Steam Deck**, and **Windows** without requiring external memory trainers.

<img width="1280" height="720" alt="Title" src="https://github.com/user-attachments/assets/b879102a-61e6-4a26-b6bb-f6e2d9937e7f" />

## Features

All options start [OFF] by default (opt-in) and can be toggled on the fly:

### World Map Menu (Hotkey K or Camp -> Open Cheat Settings)

- **Player God Mode**: Prevents all damage to the player character.
- **Horse God Mode**: Prevents all damage to the player's mount.
- **Party God Mode**: Prevents damage and casualties for all allied troops in the player's party.
- **Unbreakable Shield**: Prevents shield durability loss on block.
- **Player Stun Immunity**: Removes stagger/stun animations when taking hits.
- **One-Hit-Kills**: Defeats any enemy on hit while preserving realistic weapon proficiency XP gains.
- **Infinite Ammo**: Automatically refills arrows, bolts, throwing weapons, and bullets during combat.
- **Toggle All Cheats**: Enables or disables all 7 combat toggles at once.
- **Add +10,000 Denars**: Adds 10,000 Denars to player inventory.
- **+5,000 XP Party**: Adds 5,000 XP to all party troop stacks.
- **+5,000 XP Companions**: Adds 5,000 XP to all companions.

<img width="1623" height="911" alt="CampNewOption" src="https://github.com/user-attachments/assets/78a6c8a1-67c8-45df-af2a-f74364ab9a6e" />
<img width="1623" height="911" alt="CampCheatMenu" src="https://github.com/user-attachments/assets/25d3087f-bdd4-4757-9412-aab8997dc9f2" />

### In-Battle Overlay (Hotkey K during combat)

- Real-time HUD presentation to toggle all 7 combat features mid-battle.
- Running Speed Multiplier (on foot): Cycle between 100%, 150%, 200%, and 300%.

<img width="1623" height="911" alt="InBattleCheatMenu" src="https://github.com/user-attachments/assets/fe338d24-c524-4174-a77d-bb5984c98517" />

## Savegame Compatibility

- Existing Native Savegames: Unmodded Native savegames remain completely untouched in their own save folder (`Savegames/Native/`). You can copy an existing .sav file into `Savegames/CheatMenu/` to continue playing with the mod.
- Future Mod Updates: 20 global variable slots (`$g_cheat_reserved_1` to `$g_cheat_reserved_20`) are pre-allocated in variables.txt to keep savegames compatible across future updates.
- Note on Uninstalling: Savegames saved inside the mod store the extended global variable table and cannot be ported back to unmodded Native.

## Modified Source Files

Compared to the base Module System 1.174, only the following files were modified or added:
- `module_scripts.py`: Initializes default cheat flags (0) and reserves 20 future global variable slots in game_start.
- `module_game_menus.py`: Adds the `custom_cheat_menu` screen and hooks it into `mnu_camp`.
- `module_simple_triggers.py`: Binds hotkey K on the world map (guarded by (`map_free`)).
- `module_presentations.py`: Implements the `custom_battle_cheats` in-battle overlay UI.
- `module_mission_templates.py`: Injects `god_mode_triggers` into combat mission templates (`lead_charge`, sieges, bandit lairs, village raids, etc.).
- `build_module.sh`: Native Linux shell build script running the Python 3 compiler pipeline twice to resolve `ID_*.py` dependencies.

## Building from Source (Linux / Python 3)

1. Clone this repository:
```bash
git clone https://github.com/FreeCalradiaNow/cheat_menu_for_native_warband.git
cd cheat_menu_for_native_warband
```
2. Copy your base Native module folder to `Modules/CheatMenu` inside your Warband installation directory.
3. Set `export_dir` in `module_info.py` to point to your `Modules/CheatMenu/` directory.
4. Run the build script:
```bash
chmod +x build_module.sh
./build_module.sh
```
5. (Linux Runtime users) Set the active module via `~/.mbwarband/last_module_warband`:
```bash
mkdir -p ~/.mbwarband && echo "CheatMenu" > ~/.mbwarband/last_module_warband
```

## Credits & License

- Based on the [Mount & Blade: Warband Module System 1174 (Python 3 port)](https://github.com/kcolcy/mb_warband_module_system_1174_for_-python3) by [kcolcy](https://github.com/kcolcy).
- Licensed under the MIT License (see LICENSE).
