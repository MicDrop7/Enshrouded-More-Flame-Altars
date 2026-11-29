# More Flame Altars

**Version 1.0.0** · Enshrouded Mod Loader (Lua) + native plugin · Downloads:
[more-flame-altars-1.0.0.zip](more-flame-altars-1.0.0.zip) (players, hosts, servers without Kiln) ·
[more-flame-altars-server-kiln-1.0.0.zip](more-flame-altars-server-kiln-1.0.0.zip) (Kiln servers)
(or from [Releases](https://github.com/MicDrop7/Enshrouded-More-Flame-Altars/releases/tag/v1.0.0))

## What it does

The game lets you place **16 Flame Altars**, even with the Flame fully upgraded. This mod raises that limit:

- **32 by default** at the highest Flame level.
- **Your own number:** any limit from 1 to 255 in `config.txt`.
- **Optional bonus per Flame level:** extra altars at every Flame level, so you get more before the Flame is fully
  upgraded.

The Flame menu shows the new limit (**Altar activation capacity 32**). New altars work like any other: you can open
their menu, build around them, fast travel to them, and they are saved with your world.

### Two parts

The limit lives in the game's Flame balancing data, but the game also caps it at 16 in its own code. So the mod has:

| Part | What it does | Loaded by |
|---|---|---|
| `mods\more-flame-altars\` | sets the limit per Flame level from `config.txt` | Enshrouded Mod Loader (EML) |
| `Scripts\MoreFlameAltars.asi` | raises the game's built-in cap from 16 to 255, so the config decides | Ultimate ASI Loader |
| `kiln\native\MoreFlameAltars\` | the same plugin, for Kiln servers | Kiln |

Both parts are needed for more than 16. If a game update changes the code, the plugin leaves it alone and says so in
its log.

### Who decides

Altar placement is checked by whoever runs the world: your own game in solo or when you host, or the server on a
dedicated server. Install the mod there and on every player's game, with the same `config.txt`, so the Flame menu
shows the same limit.

## Requirements

- **Enshrouded Mod Loader (EML)**: `dbghelp.dll` from <https://github.com/brabb3l/kfc-parser/releases>, next to
  `enshrouded.exe` (or the server's `.exe`). Players, hosts and servers without Kiln.
- **Ultimate ASI Loader (x64)**: <https://github.com/ThirteenAG/Ultimate-ASI-Loader/releases>. Its dll
  (`dinput8.dll` or `winmm.dll`) goes next to the `.exe`. Players, hosts and servers without Kiln. If you already have
  a `Scripts` folder with other `.asi` mods, you have it.
- **Kiln** by Frostdev: <https://www.nexusmods.com/enshrouded/mods/301>. Only for servers using the server-kiln zip;
  Kiln runs EML mods and the plugin itself.

## Installation

> **Before first use, back up your saves.**

### Solo, or hosting a co-op world

1. Extract `more-flame-altars-1.0.0.zip` into the game folder (the one with `enshrouded.exe`), so you have:
   ```
   ...\steamapps\common\Enshrouded\mods\more-flame-altars\mod.json
   ...\steamapps\common\Enshrouded\Scripts\MoreFlameAltars.asi
   ```
2. Change `config.txt` if you want a limit other than 32 (see Settings), then start the game.

Friends who join your world should install the mod too, with the same `config.txt`.

### Dedicated server with Kiln

1. Stop the server and back up its savegame folder.
2. Extract `more-flame-altars-server-kiln-1.0.0.zip` into the server folder (the one with `enshrouded_server.exe`):
   ```
   <server>\mods\more-flame-altars\mod.json
   <server>\kiln\native\MoreFlameAltars\MoreFlameAltars.dll
   ```
3. Edit `config.txt` if you want, then start the server. Kiln loads the plugin by itself.
4. Each player installs `more-flame-altars-1.0.0.zip` in their own game, with the same `config.txt`.

### Dedicated server without Kiln

The server needs both loaders next to `enshrouded_server.exe`: EML (`dbghelp.dll`) and the Ultimate ASI Loader
(`dinput8.dll`).

1. Stop the server and back up its savegame folder.
2. Extract `more-flame-altars-1.0.0.zip` (the players zip) into the server folder:
   ```
   <server>\mods\more-flame-altars\mod.json
   <server>\Scripts\MoreFlameAltars.asi
   ```
3. Edit `config.txt` if you want, then start the server.
4. Each player installs the same zip in their own game, with the same `config.txt`.

**Rented servers:** many hosts let you switch EML on but do not allow extra DLLs such as `dinput8.dll`. Without the
ASI Loader the plugin cannot load, and the limit stays at 16. Ask your host, or use Kiln.

## Settings (`mods\more-flame-altars\config.txt`)

| Setting | Meaning |
|---|---|
| `enabled` | `true` / `false` |
| `maxAltars` | limit at the highest Flame level, 1 to 255; `-1` = the game's 16. Ships as `32`. |
| `extraAltarsPerFlameLevel` | extra altars added at every Flame level, 0 to 255. Ships as `0`. `maxAltars` still decides the highest level. |

64 altars, and 4 extra at every lower Flame level:

```
maxAltars=64
extraAltarsPerFlameLevel=4
```

Restart the game (and the server) after a change.

## Check it worked

- In game, open the Flame menu: **Altar activation capacity** shows your new limit at the highest Flame level.
- `more-flame-altars.log` next to the game or server `.exe`:
  ```
  More Flame Altars plugin 1.0.0: altar limit cap raised from 16 to 255 at exe+0x...
  ```
- The newest file in the `logs` folder (on Kiln: `kiln\logs\eml.log`):
  ```
  [More Flame Altars] v1.0.0 on client: altars per Flame level [...,15,16,16,...] -> [...,15,32,32,...] | tables changed=1 failed=0
  ```

If the plugin log says the altar limit code was **not found**, a game update changed it: the cap stays at 16 and the
mod needs an update.

## Uninstalling

Delete `mods\more-flame-altars` and `Scripts\MoreFlameAltars.asi` (on Kiln: `kiln\native\MoreFlameAltars`). Altars you
already placed above the normal limit stay and keep working, but you cannot place new ones until you are below the
limit again.

## Credits

- Enshrouded Mod Loader (EML) / kfc-parser by brabb3l: required, not included.
- Ultimate ASI Loader by ThirteenAG: required for players and servers without Kiln, not included.
- Kiln by Frostdev: for Kiln servers, not included.
- Auto Loot Plus by Dellemann: the settings reader and helper functions follow its code patterns. MIT License (the
  licence names the author as "cw"); the licence text is in `licences\MIT LICENSE.txt` in the zip.

---

More Enshrouded mods by MicDrop7: [Smart Workshop](https://github.com/MicDrop7/Enshrouded-Smart-Workshop) · [Survivor Crafting Anywhere](https://github.com/MicDrop7/Enshrouded-Survivor-Crafting-Anywhere) · [Quick Stack Area](https://github.com/MicDrop7/Enshrouded-Quick-Stack-Area) · [Free Skill Unlocks](https://github.com/MicDrop7/Enshrouded-Free-Skill-Unlocks) · [Skill Point Rewards](https://github.com/MicDrop7/Enshrouded-Skill-Point-Rewards).
