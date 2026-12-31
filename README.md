# Ghostwright

**Describe something, get a ghost of it to build. Then argue about the roof.**

Ghostwright is a client-side Minecraft mod. Mark a place in your world, say what you want there, and an AI assistant designs it to fit the land. The design appears in the world as a hologram (a "ghost") that you build yourself, or paste in creative.

![A sandstone town with a tall clock tower climbing a cliff beside a lake](images/town-4-built.jpg)

*An old savanna village turned into a cliffside town. One message, 10 minutes, 28,313 blocks, then pasted in creative.*

It is an add-on to Forgematica, the Forge and NeoForge port of Litematica. It runs Claude Code or OpenAI's Codex, whichever you have installed on your PC.

> Unofficial: not made or approved by Anthropic, OpenAI or Mojang.

## How that town was made

**1. Mark the place.** The outline follows the hills, and you can still move each side.

![A savanna village on a cliff with a green outline around it and a message that says 100 x 100](images/town-1-marked.jpg)

**2. Say what you want.** The message began with "Completely overhaul this whole area. Turn the scattered village into one grand cliffside town that climbs from the water to the hilltop." The ghost grows while Claude works. Blue is what gets built, and pink and red mark what has to go or change.

![A half-finished hologram of bridges, stairs and a tower over the old village](images/town-2-growing.jpg)

**3. Get the ghost.** Build along it by hand, ask for changes, or paste it in creative like here.

![The finished hologram of the town with the message Build ready, 28,313 blocks](images/town-3-ghost.jpg)

## What it does

- **Fits the place.** It reads the marked area block by block, so builds follow slopes, go around trees and join up with what you already built.
- **Changes by chatting.** Ask for a different roof and the rest stays. Every version is kept, with undo and redo.
- **Shows its work.** The ghost grows step by step while the assistant builds.
- **Offers ideas.** Ask for "3 different towers" and flip through them in the same spot.
- **Changes only a part.** Mark one piece of a build and only that is redesigned.
- **Uses what you have.** It can keep to the blocks in your inventory and nearby chests, or match the style of something you built. Pieces you saved, such as a lamp post, can go into any build.
- **Takes pictures.** Drop one on the window to show what you mean.
- **Shares builds.** Save one as a small file, or send it to another player on servers that have the mod.
- **Helps you gather.** It turns a build into a list of raw materials and shows which chests to go to.
- **Works with other mods.** Tick the mods whose blocks it may use.
- **Checks designs.** It looks for floating parts, blocked doors, sealed rooms and dark floors.

The [guide](docs/guide.md) explains every feature, and the [changelog](CHANGELOG.md) says what is new.

## Versions

| Minecraft | Loader | Forgematica | Status |
|---|---|---|---|
| 1.19.2 | Forge 43 or newer | 0.1.8 or newer | Main version |
| 1.20.1 | Forge or NeoForge 47.1 or newer | 0.1.10 or newer | Preview |
| 1.21.1 | NeoForge 21.1 or newer | 0.4.3 or newer | Preview |

Made on Windows. It may work on macOS and Linux, but nobody has tried that yet.

## Install

1. Install [Claude Code](https://code.claude.com/docs) or [Codex](https://developers.openai.com/codex), and log in. You need an account with one of them, and builds count towards its usage.
2. Put [Forgematica](https://modrinth.com/mod/forgematica) and MaFgLib for your Minecraft version in the `mods` folder.
3. Download the Ghostwright jar for your Minecraft version from [Releases](../../releases) and put it in `mods` as well. It goes in your own game. A server only needs it if players want to send builds to each other.

Coming from Claude Schematics, the old name of this mod? Remove the old jar first. Your settings and builds are taken over at the first start.

## First build

1. Hold a feather and click two corners to mark an area.
2. Choose **Use this area**.
3. Right-click with the feather to open the chat if it isn't open, and say what you want, such as "a small stone watchtower with a wooden roof".
4. Build along the ghost, or ask for changes.

## What leaves your PC

- Your message goes to Anthropic or OpenAI through the program you installed. With it go the blocks in and around the marked area, pictures drawn from them, and what the assistant needs to know, such as the blocks you carry, if you ask it to use only those, and any pictures or saved pieces you added.
- A build you send to another player goes through the Minecraft server you are on. It has the blocks and the name, and where it stands if you leave that on. Your chat never goes along.
- The mod never sees your login. It starts the program with its commands and file tools switched off, so the assistant can only look at the area and design in the ghost. One exception: older Codex versions can still open picture files on your PC.
- Conversations and designs are saved in your game folder, in `config/ghostwright` and `schematics/ghostwright`. Claude Code and Codex also keep their own history.

## Reporting a problem

[Open an issue](../../issues/new/choose) and fill in the form. A screenshot and `logs/latest.log` help a lot, but look through it first: it can contain your Windows user name and your player name.

## License

All rights reserved, and the source code is not public. You may play with it, record it and put it in modpacks. The [license](LICENSE.txt) has the details.
