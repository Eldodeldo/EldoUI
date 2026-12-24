# Current release

<!-- eldoui:release-docs 0.8.0002 -->

EldoUI **0.8.0002**, 2026-12-24.

[Download this version](https://github.com/Eldodeldo/EldoUI/releases/tag/v0.8.0002) · [All changes](https://github.com/Eldodeldo/EldoUI/blob/v0.8.0002/CHANGELOG.md) · [Updating](updating.md)

These notes describe this version. Migration guides keep the version numbers of the updates they explain.

### Group frames

#### New

- Nicknames: share your own nickname with your group and see the ones others share on the group frames. Both are off until you turn them on under Party and Raid Frames > General. Tooltips keep the character's name.

### Nameplates

#### New

- Frontline, a new nameplate style that new setups start with on seven of the eleven layouts. It has tall bars with the level and exact health inside, large debuffs and white arrows at your target.
- Your own nameplates stay as they are. Frontline is one click away under Nameplates > Style presets.
- The level can sit inside the bar, the name on the bar's top edge, a row over the name can show who the unit has targeted, and the target highlight has arrows right beside the bar.
- Health texts can show the percent with one decimal, as in 1.9K - 84.4%.
- Your interrupt can sit beside the cast bar with its cooldown, on your target and focus or on every enemy. It stays away on casts nobody can interrupt.
- A red border can mark a cast that is aimed at you. Both are under Nameplates > Cast bar and off until you turn them on.
- The nameplate editor: a window with a live plate over a creature or your character and a button for every part. A line shows where the part sits, and its settings are right below. Open it from the Nameplates page or with /eui plates.
- Drag a name, an icon, a row of auras or the cast bar to where you want it. Each plate type keeps its own places, and Reset position puts a part back.

#### Fixed

- Targeting an enemy whose nameplate is just coming into view no longer puts a solid box behind the plate. The target border and the threat border stay thin while the plate grows.

### Auras and cooldowns

#### New

- Class layouts: a ready setup for each talent tree of all nine classes. One click fills the Main and Utility cooldown rows, and aura groups with your debuffs, procs and heals, with your own ranks. Undo puts everything back.
- A class layout can follow your talents and keeps the lists you edited for each tree. You find it under Cooldown Manager > Class layout.

#### Fixed

- EldoUI's aura engine loads your auras again. Before, it ran without them, and /eui wa ended with "Your auras did not finish loading", also after a reload.

### Combat

#### New

- Enemy casts: one list of what the enemies around you are casting, with the target's name and the time left. Casts nobody can interrupt are gray with a shield, important ones have their own color, and a border marks a cast aimed at you.
- Spell history: your own latest casts as icons, or as bars with how long ago. Choose how long they stay, whether they show only in combat, and whether stopped casts show too.
- Both are off until you turn them on under Combat HUD, and you can move them in move mode.

### Chat

#### New

- Message buttons: up to twelve buttons that each send a message of your own to the channel you pick. Shift-click puts the message in the chat box first. Off until you turn them on under Chat > Message buttons.

### Bags and loot

#### New

- Farming is a panel with your gold and today's result, your farm run, and your dungeon run with a series over several runs. Each run shows gold and loot value per hour, the best items and the runs before.
- Loot is priced per item quality, by vendor price, saved auction price or the higher of both, and you can set your own price for an item. Items sold to a merchant during a run count as gold, and an option notes valuable loot.
- Set a gold goal and the Farming panel shows how far you are and about when you get there.
- Item tooltips show how many of an item you looted, sold to merchants and sold at the auction house, and for how much. Hold Shift for the averages.

#### Improved

- The Farming panel is always on screen, in the top left of every current layout, and a farm run starts with its Start farming button instead of on the first loot. Both are options, and the one-line bar is still there as a style.
- The Farming panel shortens its lists where the layout has little room, so it never covers the frames below it. On a spot you pick yourself it shows everything.

#### Fixed

- A farm run that paused because you were away goes on after you log out and in again. Before, it stayed paused until you went on yourself.

### Leveling and quests

#### New

- Party Quests can show a bar with level, experience and rested experience for each group member who shares theirs. Turn on Level and experience in its options.

#### Fixed

- Party Quests shows the quest progress of group members with a surname. Before, only members without one were matched.

### Windows and skins

#### New

- The macro editor can copy or move a macro between your account and your character. Your action buttons follow a moved macro, except those of your other talent group. A macro moved off the account is gone for your other characters, so EldoUI asks first.

### Notifications

#### New

- A card can tell you when a group member dies, and a chat line can name the level, class and role of someone who joins. Both are off until you turn them on under Alerts and Banners > Alerts.
