# Group

Frames and tools for playing with others.

[Back to the overview](../overview.md)

## Party and Raid

When raid frames are sorted by group, the labels beside rows or above columns show the groups currently in each one. Turn **Raid group numbers** off separately for each raid size.

Party, raid, main tank and pet frames with role, leader, status, aggro, buff, debuff, defensive and boss-mechanic indicators. Each section (party, raid sizes, main tanks, pets) has its own layout, text tags, fades, aura filters, glows and heal prediction. The empty part of the health bar stays dark and clearly apart from the frame art in every skin, and the Healer role moves the frames next to the center and makes them larger. `/eui grouptest party` (or `raid10`, `raid20`, `raid25`, `raid40`) shows test frames so you can place and style them. On WoW: Forever 1.60.2 the party frames leave out the auras the game keeps off its own party frames; **Leave out what the game hides** in the aura filter turns that off. Players who know each other by another name can share a nickname with the group, and the frames show it to everyone who wants to see it; both parts are off at first.

For healers:

- **Spell marks** show your own heal-over-time and shield spells as small squares or icons, each on its own spot and in its own color, in combat too.
- **Focus on the groups you heal** fades or hides the raid groups you did not tick. A key you pick shows them at full strength while you hold it.
- **Healer mana** lists your raid or party healers with their mana bars.

Party frames can show each member's cast bar with the time left. A watch list column beside the main tanks shows the players you add from their right-click menu, such as a second tank, and battlegrounds can use a raid tab of your choice.

## Click Casting

Bind spells and macros to clicks on party, raid and unit frames, and see every binding in the frame's tooltip. `/eui clickcast` opens the bindings window.

A binding can act on all units, only friends or only enemies, so one click can heal a friend and attack an enemy. Two options, both off at first, make bindings act on the press and let a plain left click resurrect a dead member out of combat.

Resurrecting can cover every healing click, and druids can use Rebirth in a fight. A click can also stop your cast. Share your bindings with another character or a friend as a string; EldoUI shows what is in it before it replaces yours.

## Raid Tools

A bar for leaders and assists with ready check, role check, a pull countdown, world markers, target icons and group tools. `/eui raidtools` shows it for a minute. The summon list opens with `/eui summon` and shows group members in other known locations. You can highlight short party or raid requests while the list is open, and warlocks see their Soul Shard count. Open the raid note with `/eui raidnote`. Your group leader or an assist can write and send a short note there.

`/eui groups` saves the raid groups under a name, restores them later, or sorts the raid by role. A preview shows who moves, and nobody moves until you click Move. The optional Loot button shows the loot method, the master looter and the threshold. `/eui lfg` opens the group board, which lists public group messages by activity, level and role once you turn it on.

## Instances

An Info Bar block estimates when your next instance slot will be available. The estimate defaults to five entries per hour and you can adjust it in Options. It uses EldoUI's recorded entries across your characters on the same ruleset. Turn on Count raids to include 40-player raids in the estimate. A run log lists every run with time, XP, kills, gold and reputation, and a battleground tab lists your battlegrounds with result and honor. Use Same run as last in the run log to combine entries from the same dungeon run. Reset notices tell you and your group what was reset, and Raid Tools can get a Reset instances button. `/eui instances` opens the log.

The log's **Today** tab lists the Tarnished Undermine Reals you looted since the daily reset, boss by boss, with the amount you hold against its limit. **Alts** adds your other characters. It lists what you looted, never what a boss could still give.

## Battleground Timers

Timer bars for battlegrounds: queue time against the game's estimate, time to enter, battle start, base captures from the map, the expected winner and time left from the score widgets, and when a flag is back. Skins, moves or hides Blizzard's start countdown. Shift-click puts a bar's text in the chat box (it never sends on its own). Steps back for DBM-PvP and Capping. `/eui probe bg` prints the battleground's widgets and map points, and keeps the last 20 of these reports in the SavedVariables file (`/eui probe bg clear` removes them).

In Arathi Basin the winner bar adds how many bases your side needs to hold to win, such as "hold 3 bases". While you wait for the spirit healer, a Next resurrection bar counts down to the next wave.

In Eastern Plaguelands, while you are flagged for PvP, each tower a side holds or fights for has a line in that side's color. **Eastern Plaguelands towers** in the options turns the lines off.

## Dungeon Routes

A Dungeons window (`/eui routes`) shows the packs, patrols and bosses of all 26 Classic dungeons and wings on the dungeon map or a schematic view. Pack markers show how many mobs a pack has, with a gold ring for elites; bosses are numbered in order, and patrols show their path. Each dungeon comes with a full-clear route of numbered, colored pulls. Copy it as your own route or start an empty one, then edit it on the map: click packs to add or take out pulls, drag pulls to reorder them, label and color them, and write notes, draw arrows and free-hand lines (with undo). Share a route as a string, or send it to your group with one click; with "Get routes your group sends" turned on (off by default), routes others send wait in a From your group list until you keep one. Nothing is ever sent back.

Live puts the game's own minimap on the dungeon map, large, with your arrow, your group and the rooms, and WoW: Forever's own dungeons open in Live with their boss list. Inside a dungeon, the world map (M or any map button) shows the dungeon's floor with its packs and your route instead of the game's empty instance map, with floor buttons, a Game map button, and your dot only when the game gives your position. An optional route card (off by default, movable in `/eui move`) lists the next pulls; tick them off with Done and the next pull is lit on the map. The same packs and route show on the Loot Guide's dungeon map. The data comes from the EldoUI_LootData folder; dungeons it lacks can get hand-placed packs. It is planning only: nothing is pulled, targeted or marked for you.

## Raid Loot

Paste a softres.it or That's My BiS export and every item tooltip and loot roll shows who reserved it ("SR:") or has it on their list ("TMB:"); the Loot Guide marks the items you reserved. A GDKP ledger keeps each sale, the pot, cuts and every player's payout, with a text export. Posting a line to the group is one click and off by default, and EldoUI never rolls, trades or bids for you. `/eui raidloot`.

The roll window names the item being rolled for and tags soft reservers, and can count a /roll 99 as off-spec. The Reserves page counts the group members without a reserve. Attendance records who was there for each boss and raid night, with a bench list and a copy as text or CSV.

## Ready Check Report

When a ready check starts, one panel shows what each member is missing: class buffs, flask or elixir and Well Fed, read out of combat only. Durability and the EldoUI version show for members who choose to share them (off by default). "Post to group" sends one summary line per click. `/eui readycheck`.

## Run Awards

When the last boss of a dungeon or raid is down, or a battleground is over, a card says that the awards are ready. A click opens the stage: the player who stood out most in the middle and four more beside them, as 3D characters in front of the painting of the place, each with an award and the number behind it. Every now and then one of them does a random emote move of the game, from a cheer or a dance to a flex. Everyone in the group gets one, from most damage and healing to interrupts, dispels, the best roll and the one who fell first. The tone goes from only praise to a lot of teasing, and the headline is always praise.

The numbers come from the game's own damage meter and scoreboard, read after the fight. Group members with EldoUI see the same show. **Everyone** lists each player's damage, healing, damage taken, interrupts, dispels and deaths, **Past shows** keeps the last runs, **Trophies** counts your own awards, and **Records** has your best time and numbers for each dungeon and wing. Leave before the last boss and the awards come for what you did; **End the run now** makes them on the spot. "Post to group" writes them in chat on your click. Behind the group hangs the place's own painting, a theater, the night sky, a stone hall, a tavern or nothing, with seven styles to start from. `/eui awards`, and `/eui awards test` for an example.

## Party Quests

An optional panel in a group compares your quest log with your party in three cards: Shared, Only mine and Only theirs. Share uses the game's own quest share; Ask sends one whisper per click and is never answered automatically. Party Quests is on by default, and so is "Sync with group": it shares your quest progress with group members who also use EldoUI, as addon messages only, never chat, for progress popups and a summary when the group ends. It stays silent in battlegrounds and arenas, and in raids while Hide in raids is on (the default). With Level and experience on, each member who shares it gets a bar with their level, experience and rested experience. `/eui party`.

## Blessing Plan

A small window with one row per paladin in your group and one square per class. Click a square to pick the blessing that paladin keeps up on that class, right-click to clear it. Send to group shares the plan with paladins who run EldoUI, who see their part in one chat line and on the blessing reminder's tooltip; Post in chat writes one line per paladin to party or raid chat. Both happen only on your click and never in combat, and nothing is cast for you.

Priests, mages and druids have tabs of their own and plan Fortitude, Shadow Protection, Divine Spirit, Arcane Intellect and Mark of the Wild per raid group in the same way.
