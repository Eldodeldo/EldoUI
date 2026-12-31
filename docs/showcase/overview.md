# EldoUI

This showcase describes the current version. Get published downloads from the [releases page](https://github.com/Eldodeldo/EldoUI/releases); see [Current release](../wiki/current-release.md) for the release-note reference.

**An AI-made, deeply modular UI for WoW: Forever.** 104 modules you turn on and off one by one, twelve layouts that place every frame for you, four roles on top of every layout, and one consistent look across all of it. Move anything with `/eui move`, change the look with skins and style presets, and share your setup as a string.

EldoUI stays within Blizzard's addon rules. It changes how the interface looks and where things sit, and shows only what the game gives addons. It never plays for you, and nothing acts without your click unless you turn it on.

## What you get

- **[Interface](features/interface.md)**: info bars, minimap, tooltip, maps, quest tracker, XP bars, micro menu, alerts and messages, and EldoUI skins for Blizzard's windows.
- **[Combat](features/combat.md)**: unit frames, action bars, nameplates with their own editor, buffs and debuffs, class resources, aura packs, combat text, lists of enemy casts and your own spell history, and Blizzard's combat displays and Cooldown Manager with a ready layout for every class and talent tree.
- **[Group](features/group.md)**: party and raid frames with your own heals marked, click casting, raid tools with saved raid groups, dungeon routes, raid loot lists, buff plans, battleground timers and ready check reports.
- **[Chat & Social](features/chat-social.md)**: chat with saved history and search, an account-wide ignore list, a trade board, message buttons, an instant messenger for whispers, player notes, and streamer mode.
- **[Items & Economy](features/items-economy.md)**: bags and bank across your characters, a gold ledger, the Loot Guide, the My Adventure journal, upgrade arrows, auction house upgrades for every character, merchant, mail, and trade.
- **[Quality of Life](features/quality-of-life.md)**: the Eldostar guides, waypoints, map notes, "How do I get there?" travel routes, gathering routes, the Farming panel, swapping layer, 52 Flight Games to play alone or with others, the Training window and other everyday helpers.

## The core

Every module shares the same core:

- **A guided setup** that sets up the whole UI from a preset pack in one click, or step by step: scale, layout, look, role, modules, chat, and your keys and spells. Nothing changes until you apply it, and every change can be reverted. See [Getting started](../wiki/getting-started.md).
- **Twelve layouts** built for a 1440p canvas and applied in one click, from Vanilla Original to EldoUI Center, the default. Every layout or pack change can be undone. See [Layouts and presets](../wiki/layouts.md).
- **Four roles**: Melee, Ranged, Healer and Tank, a small layer over any layout. Healer brings the group frames to the center, Tank adds threat colors.
- **Keys and spells**: five key sets for bars 1 to 3 that know your keyboard and belong to your profile, new spells on their own button, and bars a layout hides that keep their keys. See [Action bars and keys](../wiki/layouts.md#action-bars-and-keys).
- **Tour helps** that explain something new once, the first time you meet it, and one short page that sets up a new character on a profile you already made.
- **Movers**: `/eui move` unlocks every EldoUI frame. Drag with grid snap, hold Alt to place freely, click a frame to nudge it by exact X and Y, Shift-right-click to reset it, and Ctrl+Z to take back your last change. Frames you dragged stay where you put them when you change layouts. EldoUI's frames also appear in Blizzard's Edit Mode.
- **Fifteen skins** for the shared art, from Minimal Modern to Vanilla Original, and module styles for sizes, text and other presentation choices. Preset packs also include a layout; see [Layouts and presets](../wiki/layouts.md).
- **One config window** (`/eui`) with a search that finds every setting, a mark on rows you changed (right-click resets one), a Recent changes list with undo, and a What's New page.
- **Profiles** per account or character, per talent group, and per content, and **share strings** to send a whole setup or one module to a friend.
- **Safe saved data**: a copy of your settings and journal before every update, and a Saved data page that puts any of it back.
- **Blizzard UI switches**: one switch per part of Blizzard's UI. Off leaves Blizzard's version alone.
- **Accessibility**: high contrast, large text, an easy-to-read font, color-blind safe colors, sound cues, and EldoUI's own alerts read aloud by the game's text-to-speech voice.
- **Room for other addons**: the Other addons page shows who handles each job, layouts keep spots for the addons you keep, and one click moves an EldoUI frame out from under another addon's.
- **Two languages**: EldoUI's own texts in English (US) or Danish.
- **A plugin API**, so other addons add their own modules with the same look. See [Plugins](../wiki/plugins.md).

## Built with AI assistance

EldoUI is designed and written from scratch with AI assistance, and tested for WoW: Forever. The open-source work it builds on and the work that inspired it are credited in [Credits and third-party notices](../../THIRD_PARTY_NOTICES.md).
