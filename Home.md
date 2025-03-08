Welcome to the Lightning-Rush wiki!

# Preset scoreboard
You can copy the preset scoreboard below and paste on your **scoreboard plugin**. (Preferably [TAB](https://modrinth.com/plugin/tab-was-taken)) You can also customize it to your liking.

```
scoreboard:
  title: <#deb383>Lightning Rush</#ae98e2>
  lines:
  - '&7%date%'
  - ''
  - '<#dbae7c>Game state: <#ffedd8>%lightningrush_game_state%'
  - '<#dbae7c>Game time: <#ffedd8>%lightningrush_game_time%'
  - '<#dbae7c>Game players: <#ffedd8>%lightningrush_game_players%'
  - ''
  - '<#dbae7c>Weather wave: <#ffedd8>%lightningrush_game_weather_wave% [%lightningrush_game_wave_elapsed_time%/%lightningrush_game_wave_duration%]'
  - ''
```
Showcase\
![](https://i.imgur.com/QK7Ho83.png)

# Placeholders (PlaceholdersAPI)
Placeholders will appear **N/A** if the viewer player is not in a game.
- %lightningrush_game_state% — Idle/Playing
- %lightningrush_game_time% — Time elapsed since game start
- %lightningrush_game_weather_wave% — Clear/Lightning
- %lightningrush_game_wave_elapsed_time% — Time elapsed since wave start
- %lightningrush_game_wave_duration% — Duration of the current wave
- %lightningrush_game_players% — Amount of players in the game.\
> Player stats
- %lightningrush_data_lightning_struck%
- %lightningrush_data_rods_placed%
- %lightningrush_data_rods_absorbed%
- %lightningrush_data_traps_placed%
- %lightningrush_data_traps_triggered%
- %lightningrush_data_traps_activated%
- %lightningrush_data_games_played%
- %lightningrush_data_games_won%
- %lightningrush_data_games_lost%
- %lightningrush_data_kills%
- %lightningrush_data_deaths%
- %lightningrush_data_games_win_streak%
- %lightningrush_data_kills_streak%
- %lightningrush_data_best_games_win_streak%
- %lightningrush_data_best_kills_streak%

# Commands & Permissions
The main command of the plugin is `/lightningrush`, or `/lrush` for short.
### Player commands
- /lrush join \<gameId> — Joins the queue of the Game. — `no permission required`
- /lrush scores — View game statistics. — `no permission required`
### Admin commands
- /lrush setcenter \<gameId> — Set the center location of the Game. — `lightningrush.command.center`
- /lrush skipwave \<gameId> — Skip the current weather wave of the Game. — `lightningrush.command.wave`
- /lrush stopgame \<gameId> — Stop the ongoing Game. — `lightningrush.command.game`
- /lrush startgame \<gameId> — Start the Game. — `lightningrush.command.game`
- /lrush strikehere — Strikes a lightning at your location. — `lightningrush.command.strike`
- /lrush logdata \<player> — Log game statistics of a player to console. — `lightningrush.command.data`
- /lrush reload \<game_data|config|custom_drops|rods|traps> — Reloads configuration files. — `lightningrush.command.reload`

> [!NOTE]
> There is also a permission `lightningrush.admin` which contains all the permissions above.