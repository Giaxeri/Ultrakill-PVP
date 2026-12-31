# Ultrakill-PVP

PVP mod for ULTRAKILL. Fight other players with every weapon and arm in the game, with or without Steam.

![BODYCAM 01: a V1 in WHITE SPACE](docs/screenshots/bodycam-01.jpg)

## Installation

1. Download the latest zip from [Releases](https://github.com/Giaxeri/Ultrakill-PVP/releases).
2. In Steam, right-click ULTRAKILL > Manage > Browse local files.
3. Extract everything from the zip into that folder, next to `ULTRAKILL.exe`.
4. Start the game. There's a new PVP button in the main menu.

Already using BepInEx? Just put the zip's `BepInEx/plugins/Ultrakill-PVP` folder in your plugins folder.
Keep `Ultrakill-PVP.dll` and `EOSSDK-Win64-Shipping.dll` together. With r2modman, Gale or the Thunderstore Mod Manager,
you can also get it from Thunderstore, but that version only uses Steam lobbies (see below).

Everyone in a lobby needs the same version. When there's a new one, the game tells you as you press PVP: UPDATE
installs it for you, GITHUB opens the download page if you'd rather do it by hand, and DISCORD opens the server.

Mods that change health, movement, weapons, damage, parries or the game speed can't be used in PVP. When you press
PVP the game lists them: untick the ones in red and restart the game (or turn them off in your mod manager). Visual
mods are fine. Unticking a mod only adds `.pvp-off` to the end of its file's name, and ticking it takes that off again;
the mod never touches other mods' files on its own and never deletes them.

## Lobbies

The PVP button opens the list of open lobbies, with each lobby's map, mode and players; pick one to see who is in
and the host's rules, then JOIN. CREATE LOBBY makes your own, and JOIN BY ID joins a friend's. In a lobby, the host
picks the mode and the map on the lobby page, and everyone sees who is in and chats.

The list has EPIC and STEAM at the top. EPIC (the default) uses Epic Online Services, so everyone with this
version plays together, with or without Steam. STEAM uses Steam lobbies, the same ones the Thunderstore version uses,
so you can also play with those players. You can switch when you are not in a lobby; the mod remembers your choice
(`Network` in the config file). If Epic can't start, the mod uses Steam lobbies.

PLAYERS IN THE LOBBY in the pause menu (and the lobby page) lists everyone. The host can KICK a player; a kicked player
can't come back to that lobby, even if the host changes, until the host presses UNKICK. Anyone can REPORT a player to
the mod's author (see below). If the host leaves, the match goes on with a new host. Cheats are off on PVP maps unless the
host turns on ALLOW CHEATS in PVP OPTIONS.

## Custom levels

With [Angry Level Loader](https://thunderstore.io/c/ultrakill/p/EternalsTeam/AngryLevelLoader/) installed, MAPS has a
CUSTOM LEVELS tab with the levels you have in it. LOAD LEVEL FILE adds a .angry file someone sent you. The host picks
one and everyone in the lobby goes there, in VERSUS.
Everyone needs the same level file: a player who doesn't have it, or has another version, gets a message saying which
level to get and stays out. Enemies, arenas and the end of the level are turned off. Levels that need scripts only
load if their scripts are signed.

Level makers: put empty objects named `PVP Spawn` (`PVP Spawn 1`, `PVP Spawn 2`...) where players should appear; their
rotation is the way they face. Without them the mod picks spawn points on the level's floor.

## Online and privacy

- Epic lobbies go through Epic Online Services. When the main menu opens, the mod logs in to Epic with an anonymous
  account tied to your PC (no Epic account needed). It doesn't join any lobby until you press PVP and create or join
  one. To only log in after you press PVP, set `Connect at startup = false` in `BepInEx/config/giaxeri.ultrakill.pvp.cfg`.
- In an Epic lobby, the other players see your name, your profile picture and your V1 look. Your SteamID is not shared
  as plain text: the lobby only gets a code made from it, so your Steam friends can tell you are already in it when
  they invite people. Traffic between players goes through Epic's relays, so nobody sees your IP address.
- In a Steam lobby (STEAM picked, or Epic couldn't start), the people in it can see your Steam name, avatar and Steam
  ID, like in any Steam lobby, plus your V1 look. Traffic goes through Steam's relays (Steam Datagram Relay), so nobody sees your
  IP address there either.
- A public lobby shows the names of the players in it to anyone looking at the lobby list (no IDs).
- REPORT sends the player's name and id, yours, what you ticked and wrote, and the lobby (map, mode, host) to the mod's
  author, in a private Discord channel. Nothing is sent unless you press SEND REPORT.
- The mod's author can kick and ban players (a signed bans list, downloaded from this repo every few minutes; it only
  has codes made from Steam or Epic IDs, no names) and can send signed admin orders in lobbies (an EVENT message, a boss
  for everyone to fight, health, weapons, freeze). Everyone sees who sent them; a banned player sees how long is left.
- On start the mod asks GitHub if there's a newer version (you can turn it off in the same config file). There's no
  player count and no analytics. Nothing else is sent anywhere.

## Verify your download

Each release lists the SHA-256 of its zip, and GitHub also shows it next to the file. To compare, run this in
PowerShell in the folder with the zip:

```
Get-FileHash Ultrakill-PVP-V-x.zip
```

The in-game UPDATE only installs a release whose signed manifest matches (RSA-3072). The public key is
[`upvp-update.pub`](upvp-update.pub) in this repo.

## Security

When you host, the mod warns you if a player keeps taking hits without losing any health (god mode). Set
`Kick god mode = true` in `BepInEx/config/giaxeri.ultrakill.pvp.cfg` to kick them instead.

Found a security problem? See [SECURITY.md](SECURITY.md) to report it privately.

## Discord

https://discord.gg/MtmMgxhCC Feedback received!

## Controls

| Key | Action |
|-----|--------|
| T | Chat, anywhere while you are in a lobby (every key of the mod can be changed in OPTIONS > PVP CONTROLS) |
| F1 | Hide the HUD |
| F2 | Preparation: vote START NOW |
| F1 / F2 | Vote yes / no when the host asks to go back to the waiting hall |
| F3 | Teams: pick or change your team (VERSUS, when the round has teams; you can also click a team) |
| Mouse, click or 1-9 | Votes on the tablet (map, waiting hall mode and teams, music): point and tap. With a controller, a stick moves the finger, A taps and B goes back |
| Left / Right, Enter | Host, MATCH OPTIONS: change the number for the mode, DONE |
| F6 | Steam invite (also in the pause menu) |
| F7 | Leave the lobby |
| F9 | Put the mirror dummy in front of you |
| F10 | Freeze the mirror dummy |
| F11 | Sparring: the mirror dummy's projectiles hurt you |
| Punch right before a hit | Parry (Feedbacker; the Knuckleblaster only with KNUCKLEBLASTER PARRY on in PVP OPTIONS) |
| Mash whiplash | Win a whiplash clash (an extra key or mouse button can be set in OPTIONS > PVP CONTROLS; in each clash only the first one you press counts) |
| 1-5, 0 | Music vote (ARMS RACE, CORE TAG): 1-4 a song, 5 REROLL, 0 no music |
| Left / Right, mouse wheel | Lobby page: turn the maps carousel (or click a map, or the small pictures under it) |
| Hold jump at a wall | WALL RUN, when it is on (CORE TAG, or if the host turns it on) |
| :name: in the chat | An emoji, like :sob:, :skull: or :fire: (pasting emojis works too) |
| /boss NAME HEALTH in the chat | Host: a boss for everyone to fight, like `/boss minos 100k` (`/boss` lists them, `/boss end` removes it) |

To spectate, turn off PVP ENABLED in the pause menu, or pick SPECTATE in the teams panel. Fly with the movement keys
and the mouse (Jump / Slide go up and down, Dash or the mouse wheel change the speed). Fire and Alt fire follow the
next or previous player. In a round of FIRST TO X KILLS, TIME LIMIT or LAST ONE STANDING, going to spectate keeps you
out until the next round. Joining a match puts you in as a player, except in LAST ONE STANDING, where you spectate
until the next round.

## License

The release files (the DLL and the docs that come with it) are under the MIT license, see `LICENSE`. The source code
is not public. Epic's SDK parts and the other parts of the zip keep their own licenses, and the sounds' credits are
there too: see `THIRD_PARTY_NOTICES.md`.
