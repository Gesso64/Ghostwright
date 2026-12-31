# Ghostwright guide

Every feature in detail. For what it is and how to install it, start with the [README](../README.md).
Client side only, with Forgematica and MaFgLib. It designs with Claude, through Claude Code, or with OpenAI's Codex (see Claude or Codex). Where this page says Claude, it goes for Codex as well.
It places vanilla blocks, and blocks from the mods you tick (see Blocks from mods).

## Set up
- Put the jar for your Minecraft version in the modpack's `mods` folder, and remove any older version, also `claudeschematics-...jar`: the mod was called Claude Schematics up to 0.17.0
- Coming from Claude Schematics: settings and conversations are copied at the first start, and older schematics stay in `schematics/claude`. A key you set for the window has to be set again
- A server doesn't need it. It can have the same jar so that players can send each other builds, and needs neither Forgematica nor Claude for that. People without the mod can still join
- Log in to Claude Code or Codex: Settings tab, Log in. Or run `claude auth login` or `codex login` in a terminal

## Claude or Codex
- You need one of them installed and logged in on your PC. With only one, the mod finds it by itself. With both it starts with Claude
- Settings, Who's building switches between them, also in the middle of a build. The build stays, and the other one is told what is there and what was said last
- Which model: for Codex, the list comes from your own Codex, so it has what your version and account can use. Codex's own pick is the first one it offers
- If a Codex model can't think as hard as you set it, it does the most it can
- Codex sends its answer in one piece, so you don't see it type. What it says while it works and the ghost that grows step by step are the same
- Codex has its commands and helper agents switched off, may not write any file, and gets none of your own Codex settings, plugins or servers. Older versions can still open a picture file on your PC, because the switch for that is newer
- Codex keeps its conversations in its own folder, as it does with any other
- If the mod can't find it, set `codexPath` or `claudePath` in `config/ghostwright-client.toml`

## Use
- Hold a feather and right-click to open the window
- Resize the window by dragging its right side, its bottom or the corner. It remembers the size. Double-click the edge for the usual size
- Walk around with the window open: press the boots, right above Settings. It stays in sight and keeps up with what happens, while the game has your keys and mouse. To keep the crosshair and the hotbar free it may get smaller meanwhile. Escape brings the mouse back to it, and Escape again closes it. Clicking next to the window closes it as well
- Mark the area to build in: click two corners, with the feather in hand or after pressing Mark area. Include some of what the build should join up with, such as the wall of your house or the end of a path
- After the second corner you can still move the sides: hold left Alt and scroll to move the side you face, up to push it away and down to pull it back. Look steeply up or down for the top or bottom, and add Shift for 5 blocks at a time. A side can be 1 to 256 blocks long. Steep land has more ground in it, so there the limit comes sooner, and the window tells you when an area is too much. An exact box that leaves out what is deep down gives you more room. The bigger the area, the rougher the assistant's first look at the land, and the longer the game stops for a moment when you send a message. With automatic height, moving the top or bottom makes this one area an exact box. Left-click when it is right, right-click to start over
- The outline shows the size along its edges, and the side that would move is lit up. An exact box has tinted sides and marked corners. With automatic height, a line follows the ground and the sides fade out upwards. What is behind a hill is faint. Green is where you can build next, grey belongs to a build already, gold is a part you picked, and white is still being marked
- A small window shows its size and how much is built there. Choose the height, then Use this area:
  - Auto: from just under the ground to well above whatever stands there
  - Exact box: nothing goes above or below the two corners
- The area is read block for block and saved as a schematic in `schematics/ghostwright/areas`. Claude builds on top of that, and the ghost only shows what is new or has to go
- The finished schematic is that whole area with the build in it, so pasting it with Forgematica keeps the trees and the ground. It puts everything in the box back to how it was at your last message, so send one first if you built something there since. Chests, signs and other blocks that hold something and were there at that message are left alone in single player. On a server they are not when Forgematica replaces everything: see Pasting
- More room for the same build: Build area (in This build, or Make bigger before the first message) pushes the sides out block by block and shows the outline as you go. What is built stays, and your next message can use the new room
- Several areas for one message: after marking one, choose Use it, then mark another. With a build open, mark an area and choose Add to it. The areas get numbers in the world, so you can say "a tower in area 1 and a gate in area 2". Together they have to fit in 256 x 256. Claude sees the land between them but can't build there, and it is not in the schematic, so pasting never touches it
- To start something else instead, choose Start a new build here after marking
- Forgematica's own tool is never needed. An area selected with it can be picked up in This build
- `/ghostwright` opens the window as well, and so do `/claude` and `/codex`; with a request behind it, that is sent straight away. All three go to whoever is chosen in Settings. There is a key for it in Controls, unset by default
- Send a message without an area and it asks you to mark one, then sends by itself. If you would rather point at a spot (click to place the outline, scroll for size), switch Before building in the settings
- Claude picks the front from what is there, such as a path. When nothing points anywhere, it faces you
- Whatever you built or changed by hand is read again with every message, and stays
- Move carries the ghost to another spot. Supports follow the ground by themselves. The ghost stays exactly where you put it, and your next message fits it to that place. Its schematic gets the land that is there; a tree it was built around stays behind
- Chat: Enter sends, Shift+Enter adds a line, Up brings back your last message
- The slots at the top of the chat:
  - Spyglass: click a block in the world or on the ghost, then say "make this taller". Claude is told which block it is and where. It counts for one message, and only says what you mean: Claude may still change other things
  - Shears: change only one part, for one message. It asks you to mark the part, which then sits above the message box until you send or remove it, and stays on the message afterwards. Add part marks more of them for the same message
  - Bookshelf: your styles and pieces, see below
  - Painting: match the style of something you built. It asks you to mark it the first time. After that a click switches it on and off, and Shift-click lets you pick another
  - Chest: use only blocks you have, counting your inventory and chests nearby you've opened
- Pictures: drop up to 4 PNG or JPG files on the window, and Claude looks at them before it starts. They go along with one message. If Claude didn't look at one, the chat says so and it stays for the next message
- A row above the message box shows what else goes along with your next message: the block you pointed at, your pictures, how many blocks you changed by hand since the last one, and whether the painting or the chest is on. The x takes one off. Your own changes have no x, because they are always kept. When there is no room for the words, only the pictures stay; point at one to read it
- Claude is careful with what you built. If a design changes any of it, the chat says how many blocks
- Living trees keep their trunk by default: roofs, walls and floors go around it. Leaves and vines give way. Claude can also reshape a tree or clear them all when your idea calls for it. If you care either way, say so
- Claude looks at pictures of your area, builds, looks at the result and improves it before you get the ghost. That takes longer and uses more of your Claude usage than one quick answer. Claude tells you in the chat what it is up to as it goes, and the ghost appears with the first step and changes with every one after it. If you press Stop or something goes wrong, the ghost from before comes back
- Claude can build with ready-made shapes, or write small programs for curves, spirals and anything irregular. Such a program can only place and read blocks in the design. It can't reach your files or the internet, and it is stopped when it runs too long
- Ask for ideas, such as "show me 3 different towers", and you get each one as its own ghost. Previous and Next flip through them in the same place. Keep this one, or just say what to change about the one you see. The others stay in the list of versions
- A follow-up request changes the build you have. Claude decides whether that takes a touch or a new layout. If the area is too small for the idea, it tells you how much more room it would like
- Designs are checked for floating parts, blocked doors, rooms without a way in, dark floors, fences and glass panes that don't connect, and trees cut in half. That is advice: if something is meant to float or be sealed, Claude says so once and it isn't brought up again
- Undo, Redo or pick an older version, and a clock above the message box says which version your next message goes on from. Claude then leaves out what only the other version had, unless you ask for it. Click it, or the same note on a message, to see the list of versions. The x goes back to the version you came from
- This build: move the ghost with the arrow pad (it goes the way you face), turn, mirror or hide it, and switch versions
- Load schematic: brings in the placement selected in Forgematica. Cancel goes back to what you had
- Anything that would put the open build away or throw out unfinished work asks first and says what happens to it. A grey button tells you why it is grey when you point at it
- My builds: every earlier build, with its conversation and versions
- Try again and Edit message: appear when a message was stopped or failed
- Materials list: goes layer by layer if you like. What is still needed, what you have, how much is placed, and a button to copy it as text. Click a block to swap it for another one in the whole build. Stairs, slabs and the like of the same kind can go along and keep their direction. That makes a new version and uses nothing of your plan.
  - The first button switches between what is missing, what to gather for it, and everything. To gather goes back to logs, sand and cobblestone with the recipes of your world, and uses up planks and the like that you have. When there are several recipes it takes the one that needs least. It leaves out fuel and tools
  - Find chests outlines chests within 64 blocks that hold something for the build, or something it can be made of. The game only says what is in a chest while it is open, so only those you've opened since you joined count
  - Only the build counts here; Forgematica's own material list counts the land as well
- Settings: who builds, login, model, effort, size and time limits, and house rules that apply to every build. A new install uses high effort and waits up to 25 minutes. Lower the effort for quicker, simpler builds
- Everything is saved: files in `schematics/ghostwright`, the conversation in `config/ghostwright`

## Pasting
- This build, Paste it: puts the whole build into the world at once. Creative only. It asks first and says how many blocks change, which ones changed since your last message and go back, what somebody built that gets replaced, and what loses its contents. 
- Take it back, next to Paste it: puts the place back to how it was before the paste, with what was in the chests. Single player only. It works for the last 5 pastes until you leave the world, also for those with Forgematica's own key. Blocks you changed after the paste stay as you left them
- All layers are switched on for it, or Forgematica would paste only the ones on show
- What happens to blocks that are there already is Forgematica's own setting, on the Keys page. Replace everything makes the place exactly like the ghost, and is the only one that digs. Only place blocks clears nothing away. Only fill air leaves every block that is there
- Servers: Forgematica pastes with commands there, so you need permission for those. With replace everything that would also remove chests and signs that should stay, with what is in them. Paste it refuses then, and offers Only place blocks instead
- Forgematica's own paste key works too: in creative, each new version gets selected and Forgematica set to its paste mode. That key never asks. It is not set up this way where pasting goes through commands. If you set it up there yourself, nothing protects your chests
- A ghost that was just moved can be pasted once its file has the land of the new place, usually within a second. Forgematica's own key doesn't wait for that
- While Claude is building, the unfinished ghost is not selected in Forgematica, so its key can't paste it

## Styles and pieces
- The bookshelf above the chat opens the list. Click one to use it, give it another name or delete it
- A style is how new builds should look: Claude gets its materials and proportions, but doesn't copy it. One can be in use at a time
- A piece is copied block for block, such as "put my lamp post along the road". Save a piece asks for two corners. On level ground they take everything that stands there. At different heights they take just that box, such as a window in a wall. A part of the ghost works, too
- What is in chests and on signs is not kept
- They are files in `config/ghostwright/library`

## Sharing builds
- This build, Share, Save as a file: one small file in `schematics/ghostwright/shared`, with a picture next to it. It has the build and its name. The land, your chat and where it stands are not in it
- To open one, drop it on the window or click it in Share. It appears in front of you as a build of its own, and you can move it, change it and paste it
- Blocks from mods you don't have are left out, and the chat says which
- Send to a player here: pick a name from the list. They get to choose Take it, No thanks or Block, and nothing is sent before they say yes. Its place can go along, so that the ghost stands in the same spot for them
- This needs the mod on the server, or in the game of whoever opened the world to LAN, and with the other player. The button is grey when it can't work, and says why
- The server only passes builds on. It doesn't keep them
- Blocked players show in that list. Click one to unblock them

## Keys
- Settings, Keys, or Keys in This build: the Forgematica keys that matter here, and its options for pasting, easy place and picking blocks. They are Forgematica's own settings, so they change there as well
- Click a key, press one or more keys together and let go. Mouse buttons work when you click on the row, Escape leaves it without a key, a click somewhere else changes nothing, and Reset brings back Forgematica's own choice
- A red ! means that something else uses the same keys. Point at the row to see what. It still works, it is only a warning
- Paste needs stick: on, the paste key only works with Forgematica's stick in your hand. Off, one press pastes straight away
- Easy place works in survival: right-click the ghost with it on, and the right block goes there if you have it

## Blocks from mods
Works with any mod that adds blocks, because everything is read from the running game. Nothing is looked up online.

- Settings, Blocks from mods: tick the mods Claude may use. Nothing is ticked at first. Each modpack remembers its own ticks
- Ticks count from your next message on. You can also say it in the message, such as "use Create for this one, no Quark"
- Claude gets a short summary of the ticked mods and a search for the rest: by name, kind, look, or a colour to match
- Every block is checked. One that isn't in the game, or is from a mod you haven't ticked, is refused, and Claude hears what comes close
- Taking a tick away changes nothing about what is already built
- Machines and other blocks that keep data of their own are placed plain. They are not connected or set up. Blocks that take their look from such data, like framed blocks, look empty until you fill them
- Fences, walls, panes and stairs from mods join up when they follow the game's own rules. Others may only settle once placed

## Settings it doesn't depend on
- The chat names the model that built each version, and warns when Claude Code answers with a model that isn't Claude
- Claude gets its tools from the mod over MCP, on this computer only and only while it works on a message. It can look, build in the ghost, undo, keep and offer drafts, and check, and nothing else. If Claude can't reach them, the chat says so
- From Claude Code it uses only the login. Your model, effort, advisor, hooks, plugins, API keys and other `ANTHROPIC_` or `CLAUDE_CODE_` variables are left out
- From Codex it uses only the login as well. Your `config.toml`, API keys and other `OPENAI_` or `CODEX_` variables are left out. A personal `AGENTS.md` comes along whatever the mod does, so Codex is told to leave it aside
- If Forgematica is set to hide the ghost or part of it, that is switched back when a build appears
- Settings, Back to defaults: the recommended model, thinking, checks and limits
