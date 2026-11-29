MORE FLAME ALTARS 1.0.0 - Enshrouded mod

Raises how many Flame Altars you can place. The game allows 16 at the highest
Flame level; with this mod you choose the limit (up to 255).

The mod has two parts, and both are needed:
  mods\more-flame-altars\     data patch: sets the limit per Flame level (config.txt)
  Scripts\MoreFlameAltars.asi plugin: removes the game's built-in cap of 16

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

SETTINGS (mods\more-flame-altars\config.txt)
  enabled=true                  master switch
  maxAltars=32                  limit at the highest Flame level (-1 = game's 16, 1..255)
  extraAltarsPerFlameLevel=0    added to the limit at every Flame level (0..255)

  Restart the game / server after a change. Check the logs:
  logs\<date>.eml.log      [More Flame Altars] ... altars per Flame level [...] -> [...]
  more-flame-altars.log    altar limit cap raised from 16 to 255
  (game folder, or the server folder; with Kiln the data line is in kiln\logs\eml.log)

UNINSTALL
  Delete both parts. Altars you already placed above the normal limit stay,
  but you cannot place new ones until you are below the limit again.

Licence: MIT (see licences/).
