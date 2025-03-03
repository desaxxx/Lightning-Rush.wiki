Welcome to the Lightning-Rush wiki!

# Preset scoreboard
You can copy the preset scoreboard below and paste on your **scoreboard plugin**. (Preferably [TAB](https://modrinth.com/plugin/tab-was-taken)) You can also customize it to your liking.

```
scoreboard:
  title: <#deb383>Lightning Rush</#ae98e2>
  lines:
  - '&7%date%'
  - ''
  - '<#dbae7c>Game state: <#ffedd8>%lightningrush_gamestate%'
  - '<#dbae7c>Game time: <#ffedd8>%lightningrush_gametime%'
  - '<#dbae7c>Game players: <#ffedd8>%lightningrush_players%'
  - ''
  - '<#dbae7c>Weather wave: <#ffedd8>%lightningrush_weatherwave% [%lightningrush_waveelapsedtime%/%lightningrush_waveduration%]'
  - ''
```
Showcase\
![](https://i.imgur.com/QK7Ho83.png)

# Placeholders (PlaceholdersAPI)
Placeholders will appear **N/A** if the viewer player is not in a game.
- %lightningrush_gamestate% — Idle/Playing
- %lightningrush_gametime% — Time elapsed since game start
- %lightningrush_weatherwave% — Clear/Lightning
- %lightningrush_waveelapsedtime% — Time elapsed since wave start
- %lightningrush_waveduration% — Duration of the current wave
- %lightningrush_players% — Amount of players in the game.

# Commands & Permissions
The main command of the plugin is `/lightningrush`, or `/lrush` for short.
### Player commands
- /lrush join \<gameId> — Joins the queue of the Game. — `no permission required`
### Admin commands
- /lrush setcenter \<gameId> — Set the center location of the Game. — `lightningrush.command.center`
- /lrush skipwave \<gameId> — Skip the current weather wave of the Game. — `lightningrush.command.wave`
- /lrush stopgame \<gameId> — Stop the ongoing Game. — `lightningrush.command.game`
- /lrush strikehere — Strikes a lightning at your location. — `lightningrush.command.strike`
- /lrush logdata \<player> — Log game statistics of a player to console. — `lightningrush.command.data`
- /lrush reload \<game_data|config|custom_drops|rods|traps> — Reloads configuration files. — `lightningrush.command.reload`

> [!NOTE]
> There is also a permission `lightningrush.admin` which contains all the permissions above.