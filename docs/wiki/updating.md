# Updating

New to EldoUI? Start with [Getting started](getting-started.md). Check the [releases page](https://github.com/Eldodeldo/EldoUI/releases) for published downloads and [Current release](current-release.md) for the release-note reference.

Your settings are saved in the game's `WTF` folder (`WTF\Account\<account>\SavedVariables\EldoUI.lua`), not in the addon folders. Keep a copy of that folder before updating.

Version 0.7.1000 starts a fresh EldoUI profile. Earlier EldoUI profiles and presets are not supported. Updates from 0.7.1000 onward preserve supported settings; choose among the twelve presets on the [Layouts page](layouts.md).

## From a release zip

1. Close the game.
2. Delete the old `EldoUI`, `EldoUI_LootData`, `EldoUI_GuideData`, `EldoUI_MapData`, `EldoUI_Games`, `EldoUI_LootSim`, `EldoUI_Emoji`, `EldoUI_Locale_daDK`, `EldoUI_Auras`, `EldoUI_AuraOptions`, `EldoUI_AuraArchive`, and `EldoUI_AuraUpdates` folders in `Interface\AddOns`. (Unzipping over them works too, but deleting first makes sure no removed file stays behind.)
3. Unzip the new `EldoUI-<version>.zip` into `Interface\AddOns`.
4. Start the game. An update that adds a new folder, such as 0.8.0000, needs a full restart: `/reload` does not find new folders. `/eui whatsnew` shows what changed. After a big update a welcome screen with the news opens once, at your first login; `/eui welcome` brings it back, and its Earlier versions page has the screens of the big updates before it.

Releases are listed on the [GitHub releases page](https://github.com/Eldodeldo/EldoUI/releases), and the [changelog](../../CHANGELOG.md) lists what changed in each version.

## After an update

- Before an update changes your settings or your journal, EldoUI keeps a copy. One chat line tells you what changed, and `/eui data` opens the [Saved data](saved-data.md) page, where **Restore** puts a copy back.
- If a change needs a reload, EldoUI shows a banner with a Reload button.
- If a frame sits in a strange place after an update, `/eui resetlayout` puts every frame back to its layout position.
