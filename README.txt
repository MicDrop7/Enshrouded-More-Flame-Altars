MORE FLAME ALTARS 1.1.1 - Enshrouded mod

Raises how many Flame Altars you can place. The game allows 16 at the highest
Flame level; with this mod you choose the limit (up to 255).
1.1.0 added bigger build areas (optional, off by default).
New in 1.1.1: build area sizes are capped at 240 instead of 255. Above 240 the
game cannot save all of an altar's terrain, and parts of your base can vanish
when the game saves (thanks to Mercelin76 for finding this).

The mod has two parts, and both are needed for more than 16 altars:
  mods\more-flame-altars\     data patch: sets the limit and the build area (config.txt)
  Scripts\MoreFlameAltars.asi plugin: removes the game's built-in cap of 16
The build area needs only the data patch.

REQUIRES
  Enshrouded Mod Loader (EML) by brabb3l, for the data patch.
  Ultimate ASI Loader (dinput8.dll in the game folder), for the plugin.

INSTALL
  Players, solo and hosts (more-flame-altars-<version>.zip):
    Copy the "mods" and "Scripts" folders into the game folder.
  Dedicated server with Kiln (more-flame-altars-server-kiln-<version>.zip):
    Copy the "mods" and "kiln" folders into the server folder (the one with
    enshrouded_server.exe). Kiln loads kiln\native\MoreFlameAltars by itself.
  Dedicated server without Kiln: use the players zip. The server needs EML
    (dbghelp.dll) AND the Ultimate ASI Loader (dinput8.dll) next to
    enshrouded_server.exe; without the ASI Loader the limit stays at 16.
  Use the SAME config.txt on the server/host and on every player's game.
  Updating: replace the files and copy your own config.txt values back.

SETTINGS (mods\more-flame-altars\config.txt)
  enabled=true                  master switch
  maxAltars=32                  limit at the highest Flame level (-1 = game's 16, 1..255)
  extraAltarsPerFlameLevel=0    added to the limit at every Flame level (0..255)
  buildAreaScale=1.0            build area width and depth, as a multiplier (0.1..10)
  buildAreaHeightScale=1.0      build area height, as a multiplier (0.1..10)

  Build area: the game's sizes are 40, 80, 120, 160 and 160 for altar levels
  1 to 5 (the same in every direction). The scale applies to every altar,
  including the ones you already placed. Each size stays at 240 or below,
  because the game saves at most 16x16x16 terrain chunks per altar: a larger
  area loses built terrain every time the game saves. So above 1.5, levels 4
  and 5 stay at 240 (at 2.0, levels 3 to 5 are all 240).
  If you used 1.1.0 with a scale above 1.5 and lost parts of a base: load a
  save from before the loss with 1.1.1 installed, then save again.
  Bigger areas can overlap neighbouring bases; place altars with care.

  Restart the game / server after a change. Check the logs:
  logs\<date>.eml.log      [More Flame Altars] ... altars per Flame level [...] -> [...]
                           [More Flame Altars] build area per altar level ... -> [...]
  more-flame-altars.log    altar limit cap raised from 16 to 255
  (game folder, or the server folder; with Kiln the data lines are in kiln\logs\eml.log)

UNINSTALL
  Delete both parts. Altars you already placed above the normal limit stay,
  but you cannot place new ones until you are below the limit again.
  Build areas go back to the game's size. What happens to buildings outside
  the normal area is not tested: back up your save before you remove the mod
  or lower buildAreaScale.

Licence: MIT (see licences/).
