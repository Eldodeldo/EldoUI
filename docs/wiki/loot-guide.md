# Loot Guide

The Loot Guide is the part of the Journal window that answers three questions: what should I wear, where do I get it, and which quest comes next. This page explains its tabs. For your character's diary, the first tab of the same window, see [My Adventure](my-adventure.md).

Open the window with `/lg`. The tabs run along the top, and the search box finds dungeons, bosses, quests, zones, creatures and items in one go.

| Tab | What it is for |
|---|---|
| For You | The best dungeon for your level, up to six upgrades with one per slot, and how far your best set is. |
| Dungeons | Every dungeon and raid with its bosses, loot, quests, map and entry requirements. The tab is called Journal while My Adventure is off. |
| World | Rares and other creatures by zone, with their best drops for you. When your zone has no rares, a zone for your level opens. **My zone** brings you back. |
| Best in Slot | A full set for every specialization before and in the raids, the best gear for you now, and two plans of your own. |
| Wishlist | The items you starred, grouped by where they drop. |
| Attunements | Attunements, keys and long quest chains for each of your characters, with the next step named. While My Adventure is on, this page sits there under Atlas. |
| Catalog | Crafting, reputations, PvP rewards, sets, collections, world events and zone quests. |
| Database | Every item, creature, quest and place in tables you can sort and filter. |

The Loot Guide shows and suggests. It never equips, enchants, buys, rolls, accepts a quest or hands one in.

## Best in Slot

The buttons at the top pick the view:

| View | What it shows |
|---|---|
| What I wear | Your gear, and how much the best item for each slot would add. |
| Before the raids | The level 60 set to have before you raid, from quests, dungeons, crafting and vendors. |
| Raids | The level 60 set with everything the open raids give. |
| Best for me now | The best items for your specialization at your level, one per slot. |
| Set 1 and Set 2 | Your own plans. Click a slot to pick an item, and right-click the button to rename the plan. |
| Wishlist | Your wishlist by slot. |

### The two level 60 sets

**Before the raids** and **Raids** list one row per slot: the item, where it comes from, the enchant that belongs on it with its stats, and what you have of it. A row says whether you wear the item, miss its enchant, or have it in your bags, your bank or a gear set. A piece on another of your characters counts as missing. The line at the top counts the pieces and the enchants you have in place.

- **Specialization:** the menu at the top right shows the set of any class and specialization, for example to help a friend or plan another character. Your own follows the talent tree with the most points.
- **Way to play:** some specializations have more than one set, such as Ranged, Melee weaving and Melee for Survival hunters. Your choice is saved for this character.
- **By slot** lists the set from head to ranged weapon. **By place** groups it by where to go: each dungeon or raid with the pieces it still has for you, then quests, crafting, vendors and reputations.
- **Other items for a slot:** click the slot's name.
- **Try on set** shows the pieces you can see on your character in the dressing room.
- **Add my BiS** puts the pieces you do not have on your wishlist, when the set is for your own specialization.

Both sets follow your side. When a piece can only be had by the Alliance or only by the Horde, you see the one your side can get, and its source is a quest or faction of your own.

A row marked **EldoUI's pick** is a slot the known set leaves open. EldoUI fills it with the item that scores best for your specialization.

The sets are a goal, not a rule. A set assumes level 60 and a typical raid group, so an item with a little less on paper can still be right for you.

### Best for me now

This view follows your level, your gear and the **Filter**: the armor you wear, where your gear may come from and the order of your stats. The Loot Guide's pages and item tooltips use the same filter. **Plan** can look ahead to a step the game has announced. **Sim Best in Slot** runs short fights against a target dummy to rate the set, out of combat. Its results are estimates.

## Quests and their chains

Click a quest in a dungeon, in the search or in the Database to open its details. When the quest belongs to a chain, the chain is at the top:

- **Which part you are on** and how many of the chain's quests you have done, with one box per part. Hover a box for the quest's name, click it to open that quest.
- **The quest before and the quests after,** each on a card you can click. When a quest opens several others, you see those as well. When a quest has more than one way in, the heading says whether one of them or all of them come first.
- **Go to your step** opens the quest you are on or can take next.

The game's own quest window shows the same in one line, such as "Part 2 of 5". Hover the line for the chain, and for the quests that open next.

[Zone Quests](../showcase/features/items-economy.md#zone-quests) lists every quest of a zone with what you have done and what is left. [Eldostar](eldostar.md) leads you through a zone step by step.

## Catalog

| Section | What you find there | Command |
|---|---|---|
| Crafting | Every recipe of a profession: what it makes, the skill it needs, the reagents you own and where to learn it. | `/eui crafting [profession]` |
| Reputation | What each faction sells or gives at every standing, and how much you still need. **Upgrades only** and **Usable by me** shorten the list. | `/eui reputation [faction]` |
| PvP | Every reward your side can buy, with its cost and rank, and a planner that adds up the weeks. **Upgrades only** leaves out what does not beat your gear, and **Both sides** also lists the other faction's. | `/eui pvp [av\|wsg\|ab\|sets\|armor\|weapons\|mounts\|insignia]` |
| Sets | Item sets by class and kind with their pieces, sources and bonuses, and what each raid token buys. **Try on set** shows a set on your character, and **Wish all missing** puts the rest on your wishlist. | `/eui sets [name]` |
| Collections | Mounts, companions, tabards, legendary items and world epics, where they come from, and which you have. **Not learned only** hides the ones you own. Legacy Rank rewards say which rank gives them. | `/eui collections [mounts\|pets\|tabards\|legendary\|epics]` |
| World events | What is on now, what comes next and what follows later in the year, by the game's own calendar, with each event's vendors, quests and drops. | `/eui events [name]` |
| Zones | Every zone's quests, done and left, and the places you found yourself. | `/eui zones [zone]` |

Costs in honor, marks or other currencies show once you have visited the vendor.

## What the item tooltip adds

- Where the item drops or who sells it, with the chance when it is known.
- **Gear set:** the level 60 sets of your class that use the item. Hold Shift for every class.
- **New in WoW: Forever**, or what the game changed on an item that was in the original game: its quality, item level, stats and more.

The Database has a filter called **Changes** that lists only the new or only the changed items.

The Character window helps too. At level 60, hover a slot without an enchant to see the best one for your specialization.

## Where the data comes from

The data is in the `EldoUI_LootData` folder of the download.

- **Items, bosses and their loot, enchants and gear sets** are WoW: Forever's own.
- **Quests and creatures** have the titles, objectives, names and levels WoW: Forever gives them.
- **Places and drop chances** come from the original game where WoW: Forever's own are not known, so a chance can differ from what you see.
- **What you saw yourself** counts as well. With Mob and Loot Info on, tooltips show how often an item dropped for you. **Drop chances** in the Loot Guide's settings picks which of the two you see.

Items the game does not have, or that nothing gives yet, are not suggested. **Not out in WoW: Forever yet** marks loot from raids and vendors the game has not opened.

`/lg data` prints the version of the data and how much it holds.

## FAQ

**A tab is empty or says EldoUI_LootData is missing.**
Check that the `EldoUI_LootData` folder sits in `Interface\AddOns` next to `EldoUI` and is ticked in the AddOns list. See the [FAQ](faq.md#the-loot-guide-says-its-data-is-not-installed-or-chat-emoji-do-not-show).

**Best in Slot shows the wrong specialization.**
It follows the talent tree with the most points. Pick another one from the specialization menu, or spend a point more in the tree you play.

**An item, a source or a boss is wrong.**
Open an [issue](https://github.com/Eldodeldo/EldoUI/issues/new/choose) with the item's name and what the game shows. For quests, zones and boss drops, the [Journal data reports](journal-data-reports.md) page shows how to copy what your game saw.
