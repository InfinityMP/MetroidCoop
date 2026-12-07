# Metroid Dread Online Co-op

<p align="center"><img src="docs/coop-4-players.png" alt="Four players in one room, each Samus aiming a laser sight in their own colour"></p>

<p align="center">
  <a href="https://discord.gg/d6fARnrnvF"><img src="https://img.shields.io/badge/Discord-Join%20the%20community-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Join the Discord"></a>
</p>
<p align="center">
  <a href="https://github.com/InfinityMP/MetroidCoop/releases"><img src="https://img.shields.io/github/v/release/InfinityMP/MetroidCoop?include_prereleases&label=MetroidCoop" alt="Latest MetroidCoop release"></a>
  <a href="https://github.com/anarqz/Metroid-Dread-Recomp/releases/latest"><img src="https://img.shields.io/github/v/release/anarqz/Metroid-Dread-Recomp?label=recomp%20(plugin%20API)" alt="Latest recomp build with the plugin API"></a>
</p>
<p align="center"><b>💬 Find co-op partners, get help and hear about new releases first. <a href="https://discord.gg/d6fARnrnvF">Join us on Discord</a>.</b></p>

Play Metroid Dread together online, up to 4 players. A mod for the Metroid Dread (v2.1.0) PC recompilation, using
its plugin API.

## Status
Release candidate: playable with friends today, not finished.
**Progress to 1.0.0: 61%** (`11 / 18` on the checklist below: ready = 1, works with caveats = ½, in progress = 0).

| | Ready (8) |
|---|---|
| ✅ | The other players as Samus, animated: beams, missiles, free aim, laser sight, Morph Ball |
| ✅ | Doors shared |
| ✅ | Enemies and bosses shared; stronger enemies per player (room rule) |
| ✅ | Friendly fire; on death: each on their own or shared death |
| ✅ | Colours, names, chat; the host can kick, ban and mute |
| ✅ | Joining plays on the host's save; your own saves are set aside and come back when you leave |
| ✅ | Servers on your network listed under JOIN |
| ✅ | Install, updates and bug reports from the game's MODS tab |

| | Works, with caveats (6) |
|---|---|
| ⚠️ | Online servers (**Announce game online**) and the relay for strict routers: tested on one PC, not yet between two homes |
| ⚠️ | Shared items: granted only if the other player's game has that room loaded; players exploring apart can end up with different items |
| ⚠️ | Teleport to a player: only within the same area |
| ⚠️ | Cutscenes: skipped for whoever arrives later, who waits at the door; not watched together yet |
| ⚠️ | Hardcore: plays as shared death until the run restart is built |
| ⚠️ | Linux and Steam Deck: the release ships the Linux build, but it hasn't been played in game on Linux yet |

| | In progress (4) |
|---|---|
| 🚧 | E.M.M.I.: one per zone follows its chaser; grabs seen by the others and a kill counting for everyone are not built |
| 🚧 | Bombs and Power Bombs are not shown on the other players' screens |
| 🚧 | A full co-op playthrough, start to credits, with 2 and 4 players |
| 🚧 | Plugin support in the official recomp ([PR #118](https://github.com/yozander2009-stack/Metroid-Dread-Recomp/pull/118)); until then, the fork below |
## Features
- Each player has a colour: red, blue, yellow or green. You see the other players as Samus, animated as they play:
  beams, missiles, free aim, laser sight and Morph Ball.
- Doors, enemies and boss fights are shared. Friendly fire is optional.
- Teleport to a player: on the map, press A on their marker (once a minute).
- Room rules set by the host: friendly fire, what happens on death (each on their own, shared death, hardcore),
  teleport on or off, stronger enemies per player.
- Find a game: JOIN lists the servers on your network first, then the ones announced online. A host turns on
  **Announce game online** to be listed for everyone, with no port forward. You can still join by address and port.
- Cutscenes: a scene another player already watched is skipped. Players arriving during someone's cutscene wait at
  the door until it ends.

## Requirements
- Metroid Dread v2.1.0 running on the recompilation build with the plugin API, on Windows or Linux (Steam Deck
  included). Until the plugin API is in the official build, use
  [this build](https://github.com/anarqz/Metroid-Dread-Recomp/releases/latest) (0.6.1.3 or newer). One zip serves both
  systems: each loads only its own files.
- RecompLauncher users: start `Metroid Dread.exe` directly or turn off the launcher's updates for the game.
  Builds before 0.6.1.3 told RecompLauncher to update from the official project, which swaps in a build without the
  plugin API (the MODS tab disappears). If that happened, download 0.6.1.3 again.

## Install
1. Download `MetroidCoop-<version>.zip` from [Releases](https://github.com/InfinityMP/MetroidCoop/releases) (the newest
   is at the top; every release so far is a release candidate).
2. In game, open the MODS tab and use **Add a .zip** (or extract the zip into `<game>_data/mods/coop/`).
3. Enable **Online Co-op**. The game code is rebuilt once with the mod's hook points (a few minutes).

Later updates install from the MODS tab. Under Options, **Updates** picks the channel: Alpha (release candidates
included) or Stable (final releases only).

## Play
Press F1 in game and open the **ONLINE** tab: set your name and colour, then host or join a room. The host sets
the room rules there.

## Report a bug
Turn on **Debug mode** (MODS tab > Online Co-op > Options), play until the problem happens, then use
**Found a bug?** on the same page. It packs the logs and opens a new issue here.

## Build
The `mod/` folder holds the source:
- `mod.json`: the manifest and hook points.
- `coop_plugin.c`: the plugin, built as `plugin/coop.dll` (Windows) or `plugin/coop.so` (Linux).
- `dread_coop.c`: the co-op module, built as `impl/dread_coop_impl.dll` or `impl/dread_coop_impl.so` and reloaded
  while the game runs.
- `plat.h`: the few system calls the mod makes, for Windows and Linux.

Both builds use the recompilation's `runtime` folder as an include path, and link the online room client
[beholder-client](https://github.com/InfinityMP/beholder) (its `beholder.h` and static library, here in `<beholder>`).

Windows, with the clang that ships with the recompilation:

```
clang -shared -O2 -I <recompiler>/runtime -I <beholder> -I mod mod/dread_coop.c -o dread_coop_impl.dll <beholder>/libbeholder_client.a
      <recompiler>/clang/x86_64-w64-mingw32/lib/libunwind.a -lws2_32 -lbcrypt -lntdll -luserenv -ladvapi32
clang -shared -O2 -I <recompiler>/runtime -I mod mod/coop_plugin.c -o coop.dll
```

Linux, with gcc. Build on a system whose glibc is no newer than the players' (Ubuntu 24.04 works for the Steam Deck):

```
gcc -shared -fPIC -O2 -fvisibility=hidden -pthread -I <recompiler>/runtime -I <beholder> -I mod mod/dread_coop.c -o dread_coop_impl.so
    <beholder>/libbeholder_client.a -Wl,--exclude-libs,ALL -lpthread -ldl -lm
gcc -shared -fPIC -O2 -fvisibility=hidden -pthread -I <recompiler>/runtime -I mod mod/coop_plugin.c -o coop.so -ldl
```

## License
GPL-3.0-or-later. See [LICENSE](LICENSE). The online room client, [beholder-client](https://github.com/InfinityMP/beholder),
is MIT-licensed; the release zip carries its licence and third-party notices.

Made by Alexandre.
