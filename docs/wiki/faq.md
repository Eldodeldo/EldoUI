# FAQ

## Is EldoUI really made with AI?

Yes. EldoUI is designed and written with AI assistance for WoW: Forever. It follows the same rules as any other addon: it only changes the interface and never plays for you.

## Does EldoUI work on Classic Era or Retail?

No. EldoUI is made for WoW: Forever (Interface 16001 and 16002) and uses its API. It does not load on other game versions.

## Is EldoUI allowed under Blizzard's addon rules?

Yes. WoW: Forever limits what addons may do in combat, and EldoUI stays inside those limits: it changes how the UI looks and where things sit, and shows only what the game tells addons. It never plays for you (no automatic rolls, no automatic gear swaps) and never works out combat information the game hides. Where the game hides a value in combat, EldoUI shows the game's own display of it or nothing.

## The game says EldoUI is out of date

Tick **Load out of date AddOns** on the AddOns list of the character screen. This happens when Blizzard raises the interface number before a new EldoUI version is out.

## The Loot Guide says its data is not installed, or chat emoji do not show

The Loot Guide data (`EldoUI_LootData`), the guides (`EldoUI_GuideData`), the roads between zones (`EldoUI_MapData`), the games (`EldoUI_Games`), the gear simulator (`EldoUI_LootSim`), the emoji pictures (`EldoUI_Emoji`), the Danish texts (`EldoUI_Locale_daDK`) and the aura engine (`EldoUI_Auras` and three more) are separate addon folders. They must sit directly in `Interface\AddOns`, next to `EldoUI`, not inside it. A release zip already has them in the right place.

## My auras do not show, or /eui wa says no aura engine is running

Turn the engine on in `/eui wa` and reload; it has to start before you log in. If the button does nothing after an update, close the game and start it again, since the game finds new addon folders only when it starts.

Auras you made or imported in your own aura addon stay in that addon when you switch it off. To bring them along, let it run and pick **Use EldoUI's engine and bring my auras** in the settings of Aura Packs. Picking EldoUI's aura engine on the Other addons page does the same.

## Can I keep my own aura addon?

Yes. While your own aura addon is on, EldoUI's engine stays off and `/eui wa` works through your addon. You can bring your auras along to EldoUI's engine from the Aura Packs page, and go back to your addon at any time. Your addon keeps its own copy.

## Can I use packs made for FojjiCore or AnoUI?

Yes. Install the addon the pack asks for; the import names it. Its packs then work with EldoUI's aura engine or with your own aura addon.

AnoUI's class packs hang on its own player frame. Leave that frame on there and switch off its other unit frames, and EldoUI draws the rest. For every other part, EldoUI steps aside only while AnoUI's part for the same job is on; whole modules follow with the next `/reload`.

## Does EldoUI follow the game's Streamer Mode?

Yes, from WoW: Forever 1.60.2 on, where the game has one. The Battle.net names, whispers and group texts the game hides are hidden in EldoUI's windows too, with nothing to set up. EldoUI's own [Streamer Mode](../showcase/features/chat-social.md#streamer-mode) is separate: it shows aliases in place of character names, and you can use both.

## Which specialization does EldoUI use for me?

The talent tree you have the most points in. Best in Slot and the item scores follow it when you move your points, unless you pick a specialization yourself on the Best in Slot page. The setup suggests your role from the same tree. A class layout changes with your talents when you turn on **Follow my talents**.

## Another addon already does this. Do they clash?

For recognized addons, EldoUI offers choices for supported overlapping jobs: Bags stays off while Bagnon, AdiBags or Baganator is loaded, Nameplates while Plater is loaded, and Action Bars while Bartender4 or Dominos is loaded. With addons that do many small things, such as Leatrix Plus, only the parts both do step back. You pick who handles each job on the Other addons page (`/eui addons`) or in the setup. See [Using EldoUI with other addons](other-addons.md).

## Where are my settings, and how do I start over?

Your settings live in `WTF\Account\<account>\SavedVariables\EldoUI.lua`. In game, `/eui profile reset` resets the profile you use, and `/eui install` runs the setup again. To keep your current setup safe first, `/eui export` gives you a share string you can import later.

## Can I use my setup on another character or share it?

Yes. Profiles can be shared by every character on the account (`/eui profile use <name>`), and `/eui export` makes a share string that someone else imports with `/eui import`. See [Layouts and presets](layouts.md#sharing-a-setup).

## Why do some changes ask for a reload?

A few settings only take effect after the UI reloads. Forever blocks addons from reloading on their own, so EldoUI shows a banner with a Reload button instead.

## A frame is in the wrong place

`/eui move`, then Shift-right-click the frame to put it back where the layout wants it. `/eui resetlayout` resets every frame.

## How do I report a problem?

1. Type `/eui errors` to open EldoUI's error log in its own window (the Errors tab in chat shows the same log).
2. Press **Report** on the error. Review the report for personal details before copying it. The preview includes the version and basic setup details.
3. Open the [bug form](https://github.com/Eldodeldo/EldoUI/issues/new?template=bug_report.yml), paste it in, and add a few words on what you were doing.

EldoUI never sends anything by itself: a report leaves the game only when you paste it.

For a problem without an error, `/eui diag copy` gives you the version and setup details as text. Screenshots help too.

## Who made EldoUI?

EldoUI is its own addon, written from scratch for WoW: Forever with AI assistance. The open-source code, data, fonts and sounds it builds on, and the work that inspired it, are credited in [Credits and third-party notices](../../THIRD_PARTY_NOTICES.md). In game, the Thanks page (`/eui thanks`, or the Thanks link at the foot of the options sidebar) names the people who helped build it.

## Which layouts can I choose?

EldoUI offers twelve built-in presets, listed in [Layouts and presets](layouts.md). Version 0.7.1000 begins with a fresh EldoUI profile; profile and preset updates are supported from that version onward.

## Can I play EldoUI in Danish?

Yes. Pick **Dansk** under General > **EldoUI language** in `/eui` and reload. EldoUI's own texts switch to Danish; the game's own texts keep the game's language.
