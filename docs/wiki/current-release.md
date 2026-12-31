# Current release

<!-- eldoui:release-docs 0.8.2000 -->

EldoUI **0.8.2000**, 2026-12-31.

[Download this version](https://github.com/Eldodeldo/EldoUI/releases/tag/v0.8.2000) · [All changes](https://github.com/Eldodeldo/EldoUI/blob/v0.8.2000/CHANGELOG.md) · [Updating](updating.md)

These notes describe this version. Migration guides keep the version numbers of the updates they explain.

### Highlights

- EldoUI's windows and the Journal wear the game's own art: bronze frames, leather and painted icons.
- Forever Game Art is a twelfth layout: the game's own look, with every EldoUI feature behind it.
- Run Awards: after a dungeon, raid or battleground your group stands on a stage, with an award for everyone.
- World Sparkles: herbs and ore light up when you come close, and quest items keep their sparkle.
- The setup has a page for action bars 4, 5 and 6: give each a use, a place and a time to show.
- Zone maps show where each road, tunnel and pass leads, with the next zone's levels.
- Layer Hop swaps your layer with a click and works with everybody who uses a layer addon.
- Texts and icons in the windows, the setup and move mode show in full, also with Large text and in Danish.

### Setup and profiles

#### New

- The Modules step of the setup names Talent Planner, Alts and Instances first, with one line each about what they give and a tick to turn them on. Nothing is turned on unless you tick it.
- A welcome screen after each big update: the highlights with pictures from the game, every change since the last one sorted by category, and the notes of earlier versions. It opens once, at your first login, and `/eui welcome` brings it back.
- Every big version since 0.7.0000 has a welcome screen of its own now, to look through under Earlier versions, on the What's New page or with a command such as `/eui welcome 0.8.0000`.

#### Improved

- Pasting a very large string no longer makes the game stand still. The box shows the start of it and how much arrived.
- Small updates no longer open a window at login. Their changes are in the next big update's welcome screen, and on the What's New page at once.

#### Fixed

- UI amount knows every module again: Essential also turns off the map pins, zone tooltips, upgrade arrows and spell lines that came with newer modules. A module that keeps a record or opens only when you ask stays as you set it.
- With Large text the setup shows every name in full: styles, modules, addon profiles, key sets and the texts by the look previews.
- The reminder to finish the setup no longer covers the options window or another EldoUI window.
- The modules your class setup or role turns on stay on when you press Finish. Before, Class Bar and the shaman's totem bar could go off again.
- The setup suggests Ranged for Elemental Shamans and Balance Druids, no longer Melee.
- At low level, the suggested healing clicks no longer hold the same spell twice.
- Looking at another layout in the setup and going back puts the skin back too, not only the positions. Before, the other layout's skin stayed.
- Going to another layout while a style of your own choice stays, the frames that style leaves alone take the new layout's look. Before, the pet and focus frames could keep the old one.

### Layouts and move mode

#### New

- Forever Game Art is a twelfth layout that looks like WoW: Forever's own interface while EldoUI runs it. Pick it in the setup or on the Layouts page.
- Forever Game Art brings round portraits with the dragon of elites and bosses, gryphons or wyverns beside the bars, minimap buttons on the ring, and the game's frames round icons and bars.

#### Improved

- A larger style of a module now moves the frames it would cover, in every layout: bigger auras, a taller chat, a wide raid, large timers and more keep their neighbors clear, your class's stance or totem bar included. Going back to the old style puts everything back.
- The micro menu's Two rows style can be picked in Blizzard Bottom Block: the loot cards make room for it.

#### Fixed

- The boxes of the player's own power bar and of the swing timer go away when the bars are switched off, and the setup no longer warns about a bar that is not there.
- The mail, merchant, auction house, trade, bank and guild bank windows stay in their box when the screen size or the UI scale changes while they are open.
- Move mode no longer shows a bag bar box while the bag buttons sit on the bag window or are hidden.
- A window that another addon keeps out of sight comes back at the place and size you gave it.
- The names of the boxes in move mode no longer lie on top of each other, and each one can be read.
- On ultrawide screens Enemy Spotter no longer lies over the boss warnings in Blizzard Bottom Block.
- In Vanilla Original, Blizzard Bottom Block, Widescreen Edges and Open Center the focus frame and the target of target no longer cover the target's buffs and debuffs.
- The target's buffs and debuffs are clear of the totem bar in Blizzard Bottom Block, the power bar in Twin Orbs, the cooldown bars in EldoUI Center, the trinkets in Compact HUD and the boss frames in Close Combat.
- With a pet out, the pet bar in Twin Orbs no longer lies on the pet frame. In Portrait Staggered the focus's target is clear of the party, and in Vanilla Original the pet feed button is clear of the focus's target.
- In Vanilla Original the auction window opens below the focus frame with every unit frame style.
- In Twin Orbs the consumable bar with every icon shown is clear of the extra ability button.
- At the automatic UI scale, the threat meter keeps clear of the target's buffs and debuffs with every unit frame style. On 16:10 screens with a scale of your own, it has a new spot in six layouts.

### Unit frames

#### New

- A new frame art, Square Portrait: a square portrait frame with studded corners and a stepped cap behind the name, drawn in every skin. Pick it under Unit-frame graphics or Group-frame graphics; the frame shows on units whose portrait is on.
- Up to three thin lines on the health bar at percentages you choose, for example where Execute opens. Unit frames and group frames each have their own.
- A level text that is empty for players at the highest level, and a choice to hide the resting icon there.
- Click Casting can resurrect with every healing click, not only the plain left click, and druids can choose Rebirth in a fight.
- Click Casting bindings can be shared as a string, a click can stop your cast, and a binding says when the game's own Click Casting already uses that click.

#### Improved

- "Yours first" for buffs and debuffs can be turned off for real: the row then follows the sort order alone, without putting your own auras first.

#### Fixed

- "Mark buffs you can remove" works for warriors too: Shield Slam can remove a magic effect while you use a shield.
- A name set to Left or Right stands at that end of the health bar. Short names stood closer to the middle.
- The buffs of a target far away no longer show twice in the row.
- Searching the options no longer changes the name of the effects preset on the unit you edit.
- A Click Casting binding with a lower spell rank keeps that rank. It was saved as the highest one.
- Target and Open menu work in Click Casting on a click with a modifier key and on the side buttons of the mouse.
- A hunter who feigns death is no longer shown as dead on unit frames and group frames.
- Classic frames show the target's buffs and debuffs under the frame, as the game does. In Vanilla Original they went past the top of the screen.
- The pet's happiness icon no longer lies on the player frame, the pet's target or the pet bar. It takes the free side of the pet frame.

### Group frames

#### New

- Run Awards is a new module. When a dungeon, raid or battleground is over, your group stands in 3D in front of the painting of the place: one headline, four beside it, and an award for everyone with the number behind it. Group members with EldoUI see the same show.
- The characters on the Run Awards stage cheer, dance, bow and more with the game's own emote moves. Each one picks at random and in its own time, with nothing to set.
- Run Awards keeps your last shows, counts your own awards and remembers your best time and numbers for each dungeon and wing. Choose the tone from only praise to a lot of teasing, one of six backgrounds and what a post in chat holds. `/eui awards test` shows an example.
- Outside a fight, a member who drinks or eats can show Drinking or Eating in place of the health text. Turn it on under the status marks.
- Run Awards works beside a damage meter addon, also one that hides the game's own meter or clears it during the run.

#### Fixed

- On wide party bars, a big defensive buff shows beside the name instead of on top of it.
- The mark for a missing buff no longer shows on members who are out of sight.
- Names, health, role, leader and raid marks, buffs, debuffs and cooldown icons each have their own place on party and raid frames. Icons no longer cover a name or a number.
- An incoming resurrection or summon shows beside the name and "Dead", not on top of them.

### Nameplates

#### Fixed

- Enemy plates that only show in a fight come back when you reload during one.
- Style rules by name also reach a unit whose name arrives a moment late.
- The empty health bar over a dead enemy you can loot is gone.

### Action bars

#### New

- The setup has a page for bars 4, 5 and 6: give each a use (long cooldowns, before a fight, travel and professions, pet care or your own buttons), a place that fits your layout and a time to show. Take a ready-made set or mix your own, in every layout.
- Bars 4 to 6 can fill their empty buttons with the spells you know for their use, if you tick it. Your own buttons stay, and `/eui fillbars undo` takes the spells off again.

#### Improved

- A hidden bar keeps clear of the cast bars under the unit frames when it shows on mouse over.

#### Fixed

- The macro editor and the spell rank check no longer offer to raise a rank in macro text. WoW: Forever casts your highest rank from a macro, so they say that, and how to keep a lower rank on a button.
- A percent sign in a macro no longer stops the macro editor from coloring the text.
- The micro menu keeps the size of its box, whatever Edit Mode's own size for it is.
- Icons on action buttons larger than 41 pixels are no longer cut at the edges.

### Auras and cooldowns

#### Improved

- The aura engine is updated. Entering and leaving a fight costs less, auras show right after login, one aura on a unit frame or nameplate sits on that frame, and total duration, remaining time and stacks can be combined.

#### Fixed

- The aura filter "Cast by a player" says what it does: it covers every player's auras, not only yours.
- Imported auras with the triggers DBM Timer, DBM Announce, DBM Stage, BigWigs Timer, BigWigs Message or BigWigs Stage keep them and work with that boss mod. If you imported such an aura before, import it again.
- An aura for a boss stage goes away when the fight is lost, not only when it is won.
- Auras for a boss timer follow it when it is paused, and go away when it is stopped early.
- A new aura with the trigger "Item Bonus Id Equipped" no longer gives an error before you choose a slot.

### Combat

#### New

- Battleground Timers has a line per flag in Warsong Gulch: at base, carried and for how long, or dropped. In Darkspear Islands it shows how long the center flag has been carried.
- A trail of light behind the mouse cursor, off until you turn it on. The cursor ring can also grow and change color while a spell waits for you to pick a target.
- Post the last fight from the game's damage meter to your group with a button in its options or with `/eui meter report`. You choose damage or healing and how many players. Nothing is posted by itself.

#### Improved

- The bandage button shows how long Recently Bandaged still lasts.

#### Fixed

- Battleground timers show again when another battleground addon's own map or timers are switched off.
- Buff reminders set to Automatic start with what fits your role: Blessing of Wisdom and Concentration Aura for healing Paladins, Seal of Fury for tanks. What you cast yourself still wins.

### Info Bar

#### New

- The tooltip of the Hit block says how much hit you still miss to 8%, or that you have reached it. For hunters it looks at ranged hit.
- An Expertise block, and at level 60 the Defense tooltip says how much you miss to 440.

#### Improved

- On your own panels no text is cut short. A long zone or faction name takes room from its shorter neighbors, and in a narrow panel the texts get a little smaller together. If one still doesn't fit, pointing at it shows all of it.
- The dashboard gives long labels and values the room they need, so names, amounts and percentages show in full.
- The Zone tooltip says in words who holds the zone, such as Contested or Alliance territory, in its color. Free-for-all and combat zones show in red, on the minimap too.
- The Training, Attunements, Journal, Gear, Honor and Rares blocks have a normal label, so you can hide it, rename it or pick its color like on every other block.
- The repair cost says "at least" when the game does not tell the price of every damaged item.

#### Fixed

- The Hearthstone, zone, coordinates and quest blocks can be clicked at their new spot after a move, also while the first info bar is hidden.
- The Quests tooltip marks finished quests as done again, and says how many more there are when the list is longer than it shows.
- Your level and what follows from it update the moment you level up. "This level" in the Played tooltip starts over at a new level.
- The Played block's session goes on after a reload, the same as the gold and XP rates.
- The Reputation block shows the faction's whole name.
- The Group block counts members who go offline or come back right away, and the Friends block follows Battle.net friends who log on or off.
- The Currencies block follows "Show on backpack" at once, and a dashboard no longer waits to show a new error, training or rare.
- The Time and Date tooltips show today's events and the next guild event without the calendar having been opened first.
- Gold on its way shows its arrival in your own clock style, and leaves the Gold block when it has arrived.
- The Profession block shows your profession when only the second slot is filled, and its tooltip says so when you have none.
- Blocks no longer say their name twice, such as "Rolls No rolls" or a tooltip with two titles, and a click is only named when it does something.

### Chat

#### Fixed

- When two chat lines hold the same text, the new one gets its clickable link instead of the old one.
- Turning the right chat panel off also takes its box out of move mode.
- A web address that ends in a bracket is copied whole.

### Bags and loot

#### New

- The item total on the loot feed's icons can count your bank too. It is a choice under Total in bags.
- Middle-click an item in your bags to keep its place. After a sort, EldoUI puts it back in its slot. Middle-click again to free it, or free every place at once in the options.
- Choose your own keys for Post, Skip and Cancel on the Quick Sell and Cancel Undercut tabs. One press does one thing, and the keys keep their normal job everywhere else.

#### Improved

- With another auction addon on, the window keeps EldoUI's look and place. That addon's shopping, selling and canceling tabs and its price lines do their jobs, and all tabs fit in the window, however many addons add one.
- The Farming panel is drawn in the game's own art: leather in a gold edge, a coin in its header, coin icons and a large figure for your rate. Game art on its page picks your skin's edge instead, or turns it off.
- A graph on the Farming panel shows how your gold and loot per hour moved during the run.
- No text on the Farming panel or its one-line bar is cut short. With large text or a narrow panel a row leaves out its small coins first, then a long name goes on a second line.

#### Fixed

- The Farming panel shows its tooltip while a farm run is on, and Settings in its menu opens the Farming page.
- A tab that another addon adds late takes its place in the row, also when the row already has two lines.
- The bar under the mailbox goes away with it when a mail addon shows its own window instead. It stayed alone at the edge of the screen.
- Repairs from the guild bank are only reported when the bank paid. What it did not cover is paid with your own gold.
- Junk is no longer sold from a bag you left out in the game's own bag menu.
- In Danish, the Farming panel says how many instance resets you still have in the right words.

### Journal

#### New

- The Attunements tab has the quest chains of WoW: Forever's own dungeons: Hall of Thanes, Ruins of Lordaeron, Excavation Site: Wetlands, City of Dalaran, Drowned City, Krol'dok Stronghold, Alcaz Prison and Blackmaw Hold.
- Attunements also shows what your side has to do first for the Dalaran Sewer Key, the Krol'dok Compound Key and the Cozy Sleeping Bag.
- A gear planner's JSON export can be pasted as a wishlist, in the wishlist's Import or in `/eui import`. Items that are not in WoW: Forever are named instead of added.
- Best in Slot has an easier set before raids for Hunters and Elemental Shamans. Easier to get, above the character, switches to it.
- The Journal wears the game's own art too: window frame, tabs, cards and buttons, and a picture for every dungeon and raid.
- The Journal knows the quests of WoW: Forever: about 1,500 more with giver, place and level, on Zephras Isle, in Riverglades and in the new dungeons too.

#### Improved

- Dungeon and raid pages show round boss portraits.
- Item pages show the game's own tooltip lines, and names, quality and levels come from the game itself.
- Classic quests that WoW: Forever changed show their new giver, level, side and class.
- Another 119 quests of WoW: Forever have their giver and place, most of them in Riverglades.

#### Fixed

- Best in Slot shows a warrior's belt in the sets before the raids.
- The sound for a new place in My Adventure has a name in its menu and can be picked again.
- The note on far milestones reads right in Chinese, French, Korean, Portuguese, Russian and Spanish.
- Names, headings and cards are readable in full at every text size, and no icon is cut at an edge.
- "New standing" shows only when you rise to a new standing with a faction. It came with the first reputation you earned after every login. Repeats that were written in your journal are taken out, with a backup made first.
- Opening a closed group in the game's skill list no longer writes its skills in your journal as new.
- Items that are not in WoW: Forever are gone from the lists, and the drops of Noboru the Cudgel and Teremus the Devourer are in.
- Gear no longer shows a Classic drop chance that does not hold in WoW: Forever.
- Six Stormcloth patterns point to the recipes WoW: Forever has.
- Quests show the level, required level, items and money the game itself gives, and mount and cloth donation quests show for the right race and side.

### Leveling and quests

#### New

- World Sparkles is a new module, on from the start. Quest items you can pick up keep the game's own sparkle, also after a graphics preset turns it off.
- The herb or vein you come close to gets a light, rising sparks and its name, out of combat and for the gathering professions you know. Gray means your skill is too low. Pick a style, size and colors, or switch it off, under World Sparkles.
- To find herbs and ore, World Sparkles turns the game's Interact Key on in the open world. Your own setting is back in combat, while you rest and in instances, and one switch leaves it alone.
- Right-click a goal in the guide window to point the arrow at it, show it on the map or leave the quest out. A quest you leave out no longer holds up the guide, and neither do the quests that need it.
- The step count in the guide window opens a list of every step, and a click takes you there. The next steps now show under your goals, with a thin progress bar at the top.

#### Improved

- The XP bar styles Classic, Leveling and Endgame are slimmer, so they fit under the action bars in every layout. Classic is 1024 px long, like the old bar. Set Length to Full for the whole screen.
- The quest helper leaves a quest that flags you for PvP to you.
- The guide arrow now finds thousands of quest givers, camps, merchants and trainers it had no place for.
- Items a later step of your guide asks for are kept out of the junk sale, and their tooltip says what they are for.

#### Fixed

- The guide arrow points at the right spot in Mulgore, the Eastern Plaguelands, the Redridge Mountains and Stormwind City again.
- More than 30 guides have corrected places, notes and requirements for WoW: Forever.

### Map and minimap

#### New

- Zone maps show an arrow at each road, tunnel and pass into another zone. Hover shows that zone's level range and whose territory it is, a click sets a waypoint, and Zone exits in Transport Maps turns the arrows off.
- Layer Hop is a new module, off until you turn it on. Swap layer asks players in your zone for an invite: you accept, the game moves you, and EldoUI leaves the group again. `/eui layer` opens it.
- Layer Hop works with everybody who uses a layer addon that shares its messages, with or without EldoUI. Its window shows each step and how many of the hour's ten swaps the zone has left.
- Help others in Layer Hop lets your character invite players who ask for your layer. You can swap with it on or off, and a swap never turns it on again.
- Layer Hop has a page for the language the game uses to put players together, and a small bar and a minimap button that keep the swap button at hand.

### Windows and skins

#### New

- At level 60 the character window marks gear without an enchant by itself, and pointing at the slot shows which enchants suit you. Turned off it stays off, whatever style you pick. A cog on the setting marks gear below level 60 too.
- What other addons add to the game's windows takes EldoUI's look too: buttons, tabs, boxes and panels in the mailbox, the auction house, at vendors, in professions and in every other window.
- Two addons that hang something on the same spot beside a window no longer cover each other. This and the shared look can be turned off under Window Skins.
- EldoUI's windows wear the game's own art, with every skin except High contrast: a bronze frame around leather, the game's tabs, check boxes, sliders and scroll bars, and painted icons in the options and the setup.
- To get the plain windows back, open Appearance, then Windows, and set The game's own art to Always off. Follow skin keeps the art to the skins WoW Forever and Forever Game Art. Bars and frames keep the look of your skin.
- Forever Game Art is also a skin of its own, so any layout can wear it, and Forever frames is a new style for unit frames and group frames.

#### Improved

- Empty lists keep their picture and text inside the window at every size, and gray text in windows is lighter and easier to read.
- Panels in the skin WoW Forever are evenly dark, without a lighter box in the middle.
- Quiet pictures of the game lie behind the pages of some windows: your class's crest in Alts, Training and Talents, the profession you plan in the Profession Planner, and scenes in the Death Log, the Ready Check Report and the Flight Games.
- With the game's own art, menus, pickers and questions wear leather in a slim bronze frame, and the tabs under the mail, merchant, auction, bag and character windows hang from the window like the game's own.
- With Large text on, buttons, headers, cards and lists in EldoUI's windows grow with their text, in English and Danish. A line that is still too long for its place shows whole when you point at it.
- The cards of the Flight Games are as tall as their text needs, with fewer beside each other when the text is large.
- An open window takes a new text size at once: its title, its small choice buttons and the names in the Volume panel stay whole.
- With large text the suggested talent path shows its whole name, and the second line of a window's heading stands clear of the line below it.

#### Fixed

- With Large text on, the line under a window's tabs no longer runs through the letters, and small labels get a box that fits their text.
- A window that closes while you drag it no longer sticks to the cursor.
- Long texts no longer run past the edge of their window, for example in the mail, blessing, reminder, macro, restock and raid loot windows, and no line runs through a title.
- With Large text on, alerts, the rare card, the summon prompt and the names on party, raid and boxed unit frames show in full. Before, their lines could lie on each other or be cut.
- The hint at the bottom of the mail log and the two fields above the restock list have their full height.
- Long menus and lists end on a whole row, so no text is cut at the bottom, and a list with one choice opens at your choice.

### Notifications

#### Fixed

- A Fanfare style picked before Fanfare is turned on keeps each moment's name, trigger and text. Profiles where they were lost are repaired.

### Other addons

#### New

- A farming tracker, the disenchant and lockpick buttons for your bags and a chat restyle addon get a spot in the layout when you keep them: on the farming spot, on a free place by the bag bar, and in the chat box. Move one yourself and it stays where you put it.

#### Improved

- When a raid addon brings its own ready check panel, the Other addons page asks which of the two opens on a ready check.
- With one more all-in-one addon on, EldoUI leaves selling gray items and repairing to it. Two more gold trackers are listed as running next to EldoUI's own.

### Options

#### New

- Changed settings, under Profiles, lists every setting you changed, next to its default. Click one to go to it, put one back, or put all of them back. What your layout, style and role set is left out.

#### Fixed

- The options window closes in combat again after you have looked at the Flight view settings.
- With Large text or in Danish, long choices, names under icons, the setup's cards and the move mode panel are no longer cut short or on top of each other. The boxes grow with their text.
- The previews are as tall as what they show, and long descriptions are no longer cut short.
- The version, memory and CPU line at the bottom of the options list shows in full, also with Large text.
- Texts that stayed English when EldoUI is set to Danish are in Danish: map note groups, addon spots, route tools, hunts and talent paths.
- Removing the last trigger in Fanfare no longer raises an error.

### Performance

#### Improved

- A new chat line costs the same however many lines a chat window keeps. Before, each reshaped line made EldoUI look through all of them, up to 2000.
- The Flight Games load when you open them, not with the rest of EldoUI at login.
- In a long fight, the marks on buffs you can remove are refreshed once when it ends, not once for every change during the fight.

### Localization

#### Fixed

- The DPS and HPS tooltips are in Danish outside a fight too.

### General

#### New

- Creature names can be hidden while you fish, so nothing covers the bobber.

#### Improved

- Louder splash also turns sound effects on, and keeps them on while the game is in the background. Your own settings come back when you stop fishing.
- Money is written with letters instead of coin pictures while the game's color-blind mode is on.

### Classes

#### Fixed

- **Druid:** The class setup for Balance has Moonfire and Hurricane, and no longer fills the Cat Form bar.
- **Hunter:** The class setup adds the Feed Pet macro once you know Feed Pet.
- **Hunter:** The cast bar shows the ticks of Mend Pet.
- **Mage:** The Consumable Bar with every icon shown no longer covers the frame beside it in four layouts.
- **Shaman:** The class setup puts your highest rank of Lightning Shield and your weapon imbues on the bars, with Windfury for Enhancement and Flametongue for Elemental and Restoration.
- **Shaman:** The cooldown bar shows the shield and imbue you cast last, or the ones for your role. Before, it stayed on Lightning Shield and Rockbiter Weapon.
