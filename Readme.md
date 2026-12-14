# **Mount & Blade: Warband – Native Cheat Menu (v1.1)** (Linux & Python 3 Build)

A self-contained **Cheat Menu mod for Mount & Blade: Warband** (Native 1.174), built and compiled natively on Debian Linux using Python 3. Designed to work seamlessly across **Steam Linux Runtime**, **Proton**, **Steam Deck**, and **Windows** without requiring external memory trainers.

> **Why use this instead of built-in `Ctrl+X` cheats?**
> * **Steam Achievements stay enabled:** Unlike checking *"Enable Cheats"* in the launcher, Workshop mods do not disable achievements.
> * **AI never benefits from your cheats:** All combat modifiers target only the player and allied agents (`trp_player` / `agent_is_ally`) — enemy troops never get buffed weapons or god mode.

<img width="1280" height="720" alt="preview" src="https://github.com/user-attachments/assets/cf1ec4fa-47c4-457f-ba61-3d5129d16c53" />

## Features

All toggles start **[OFF]** by default (opt-in) and can be switched on the fly:

### World Map Menu (`Camp -> Open Cheat Settings`)
<img width="1623" height="911" alt="CampNewOptionsCompressed" src="https://github.com/user-attachments/assets/df7f1ff1-bb9b-4450-abe0-fed33c9b9b38" />

Organized into 4 clean categories:

#### 1. Combat Cheats
- **Player God Mode**: Prevents all damage to the player character.
- **Horse God Mode**: Prevents all damage to the player's mount.
- **Party God Mode**: Prevents damage and casualties for all allied troops in the player's party.
- **Unbreakable Shield**: Prevents shield durability loss on block.
- **Player Stun Immunity**: Removes stagger/stun animations when taking hits.
- **One-Hit-Kills**: Defeats any enemy on hit while preserving realistic weapon proficiency XP gains.
- **Infinite Ammo (Player)**: Automatically refills arrows, bolts, throwing weapons, and bullets during combat.
- **Infinite Ammo (Party & Companions)**: Automatically refills ammunition for all allied ranged troops and companions.
- **Toggle All Combat Cheats**: Enables or disables all 8 combat toggles at once.
<img width="1920" height="1080" alt="Combat Cheat Menu  In v1 1 Infinite Ammo for Party   Companions has been added" src="https://github.com/user-attachments/assets/36976bd7-0c81-456e-a56a-feff6080eaae" />

#### 2. Character, XP, Healing & Economy
- **Add +10,000 Denars**: Adds 10,000 Denars to player inventory.
- **Add +10,000 Player XP**: Adds 10,000 XP directly to the player character.
- **Add +5,000 XP Party**: Adds 5,000 XP per soldier to all regular party troop stacks.
- **Add +5,000 XP Companions**: Adds 5,000 XP to all companions.
- **Add +2 to All Attributes & +20 Weapon Points**: Raises Strength, Agility, Intelligence, and Charisma by +2 and grants +20 proficiency points.
- **Add +50 to All Weapon Proficiencies**: Increases all 6 weapon proficiencies by +50.
- **Heal Player & Entire Party**: Instantly restores 100% HP to the player, companions, and all wounded troops.
- **Refill Food Variety**: Adds Bread, Dried Meat, Cheese, Apples, and Wine to your inventory.
- **Give Butter**: Adds a stack of Butter to your inventory *(Praise Harlaus!)*.
- **Maximize Inventory Space**: Maxes out the Inventory Management skill and adds 3 Pack Horses.
<img width="1920" height="1080" alt="Character, XP, Healing   Economy Cheat Menu  Most options here came new with v1 1" src="https://github.com/user-attachments/assets/080510e6-84e9-45b9-a4a8-464f01bb4af0" >

#### 3. Renown, Morale & Diplomacy
- **Always Max Party Morale**: Keeps party morale locked at 100 on the world map.
- **Add +200 Renown**: Increases renown (and party size limit) by +200.
- **Add +50 Honor & +30 Right to Rule**: Boosts honor and Right to Rule for mid/late-game kingdom management.
- **Make Peace & +30 Relation with All Kingdoms**: Ends active wars and improves relations with all 6 factions.
<img width="1920" height="1080" alt="Complete new Renown, Morale   Diplomacy Cheat Menu" src="https://github.com/user-attachments/assets/4d0236e3-4278-4210-b976-9afc4167a873" />

#### 4. Recruit Troops
- **Recruits & Top-Tier Elite**: Instantly add +10 lowest-tier recruits or +10 top-tier elite troops (Swadian Knights, Vaegir Knights, Khergit Lancers, Nord Huscarls, Rhodok Sharpshooters, Sarranid Mamlukes) to your party.
<img width="1920" height="1080" alt="New Recruit Troops Cheat Menu" src="https://github.com/user-attachments/assets/b1c794ea-5374-4f5e-bbf4-3a31e2b334f0" />

### In-Battle Overlay (Hotkey `K` during combat)

- Real-time HUD presentation to toggle all 8 combat features mid-battle (including Party Infinite Ammo).
- **Running Speed Multiplier (on foot)**: Cycle between 100%, 150%, 200%, and 300%.
- **Kill All Enemies (Instant Win)**: Defeats all remaining enemy soldiers on the map (great for stuck siege bots).
<img width="1920" height="1080" alt="Openclose the In-Battle Cheat Menu with hotkey ‘K’" src="https://github.com/user-attachments/assets/ca5cb801-25fe-4953-b551-42d133f28493" />

## Savegame Compatibility

- **Existing Native Savegames**: Unmodded Native savegames remain completely untouched in their own save folder (`Savegames/Native/`). You can copy an existing `.sav` file into `Savegames/CheatMenu/` to continue playing with the mod.
- **Future Mod Updates**: 20 global variable slots (`$g_cheat_reserved_1` to `$g_cheat_reserved_20`) are pre-allocated in `variables.txt` to keep savegames compatible across updates (v1.1 uses slots 1–4, leaving 16 slots free).
- **Note on Uninstalling**: Savegames saved inside the mod store the extended global variable table and cannot be ported back to unmodded Native without manually trimming the variable table in a savegame editor.

## Modified Source Files

Compared to the base Module System 1.174, only the following files were modified or added:
- `module_scripts.py`: Initializes default cheat flags (0) and reserves 20 future global variable slots in `game_start`.
- `module_game_menus.py`: Adds the categorized `custom_cheat_menu` screens and hooks into `mnu_camp`.
- `module_simple_triggers.py`: Binds hotkey `K` on the world map (guarded by `(map_free)`) and handles Always Max Party Morale.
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
- Licensed under the MIT License (see `LICENSE`).


<img width="1920" height="1080" alt="‘Refill Food Variety’ and ‘Give Butter’" src="https://github.com/user-attachments/assets/20d1a3fb-5ab4-450d-a8db-87a8d7496fd8" />

<img width="1920" height="1080" alt="Several cheats at your disposal to add player XP, attribute points, skill points and weapon points, etc" src="https://github.com/user-attachments/assets/735ef53b-b15a-4ef6-9b95-2fd126f1a129" />
