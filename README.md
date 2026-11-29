<p align="center"><img src="logo.png" width="160" alt="MineZoc The Bot"></p>

# MineZoc The Bot

A Fabric mod for **Minecraft 1.21.11** that adds **MineZocTheBot**: a server-side *fake player* you can
spawn and control with commands (in the style of HeroBot), plus a small chat helper.

Bots are real players as far as the server is concerned: they have an inventory, take damage, mine blocks,
fight, use items, ride things, and show up in the player list. They just have no client, so you drive them
with commands.

## Install

1. Install Fabric Loader (0.18+) and **Fabric API** for 1.21.11, Java 21.
2. Put the mod jar in `mods/` (server, or singleplayer with cheats on).

## Quick start

```
/minezoc spawn                         spawn MineZocTheBot where you stand
/player MineZocTheBot look at ~ ~ ~    face a point
/player MineZocTheBot attack continuous
/player MineZocTheBot status
/minezoc remove
```

Bot control needs operator permission (level 2). `/minezoc`, `/minezoc help`, `/minezoc list`
and the chat helper work for everyone.

## Commands

### Spawning

| Command | Output |
|---|---|
| `/minezoc spawn [name]` | `[MineZoc] Spawning MineZocTheBot...` then `MineZocTheBot spawned at 12.5 64.0 -3.0 in minecraft:overworld (survival).` and the bot says hello in chat |
| `/playerspawn <name> [at <pos> [facing <yaw> <pitch> [in <dimension> [gamemode <mode>]]]]` | same, at the given place. Also `/playerspawn <name> gamemode <mode>` |
| `/minezoc remove [name]` | `MineZocTheBot left the game.` |
| `/minezoc list` | `1 bot(s) online: MineZocTheBot` |

Any name of 1-16 letters, digits or `_` works. The skin comes from the Minecraft account with that name,
if one exists, otherwise the bot gets a default skin.

### Controlling a bot: `/player <bot> ...`

| Subcommand | What it does / output |
|---|---|
| `stop` | stops all movement and actions: `MineZocTheBot: stopped everything it was doing` |
| `kill` | kills it (it respawns unless `botLeaveOnDeath` is on) |
| `disconnect` | removes it without a death |
| `status` | health, food, position, rotation, held item and current actions (see below) |
| `say <message>` | the bot sends a chat message |
| `tp here` / `tp <x y z>` | teleport the bot |
| `move [forward\|backward\|left\|right]` | walk; bare `move` stops walking |
| `sneak [true\|false]`, `sprint [true\|false]` | toggle |
| `look north\|south\|east\|west\|up\|down` | face a direction |
| `look at <x y z>` / `look <yaw> <pitch>` | face a point / exact angles |
| `turn left\|right\|back` / `turn <yaw> <pitch>` | rotate relative to now |
| `attack`, `use`, `jump`, `swapHands`, `drop`, `dropStack` | with no argument this **stops** that action |
| `... once` | do it one time |
| `... continuous` | hold it every tick (e.g. keep mining, keep eating) |
| `... interval <ticks>` | repeat every N ticks (e.g. `attack interval 12`) |
| `drop\|dropStack all\|mainhand\|offhand` | drop from inventory |
| `hotbar <1-9>` | select a hotbar slot |
| `mount [anything]` / `dismount` | ride the nearest boat, minecart or horse (or any entity) |

Example `status` output:

```
[MineZoc] MineZocTheBot (survival)
  Health 20.0/20, food 20
  Position 12.5 64.0 -3.0 in minecraft:overworld
  Looking yaw 90.0, pitch 0.0
  Holding Diamond Pickaxe x1 (hotbar slot 1)
  Doing: moving forward, attacking (continuous)
```

### Settings: `/minezoc setting [name] [true|false]`

Saved to `config/minezoc_the_bot.properties`. `/minezoc reload` re-reads the file.

| Setting | Default | Meaning |
|---|---|---|
| `botLeaveOnDeath` | false | bots disconnect on death instead of respawning |
| `allowListingBots` | true | bots appear in the player list |
| `allowOfflineNames` | true | allow made-up names that aren't real accounts |
| `chatBot` | true | MineZocTheBot answers `!commands` in chat |
| `botChatter` | true | greets joining players and reacts to deaths |
| `announceActions` | true | print a confirmation after each command |

### Chat helper

Type `!command` in chat (or `/minezoc chat command`). MineZocTheBot answers as `<MineZocTheBot> ...`.

`help, hello, about, time, day, weather, coords, biome, players, bots, ping, roll [sides], flip, 8ball <question>, joke, tip, fact`

## Build

Requires JDK 21.

```
./gradlew build          # Windows: gradlew.bat build
```

The jar is `build/libs/minezoc-the-bot-1.0.0.jar` (not the `-sources` one).
To test in a dev client: `./gradlew runClient`.

## Notes

* Server-side: players don't need the mod to join a server that has it.
* Not compatible with Carpet's `/player` command (both define `/player`) or HeroBot. Use one of them.
* Credits: the fake-player technique follows Carpet Mod (MIT). See `NOTICE.md`.
