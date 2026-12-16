# Current release

<!-- eldoui:release-docs 0.7.4004 -->

EldoUI **0.7.4004**, 2026-12-16.

[Download this version](https://github.com/Eldodeldo/EldoUI/releases/tag/v0.7.4004) · [All changes](https://github.com/Eldodeldo/EldoUI/blob/v0.7.4004/CHANGELOG.md) · [Updating](updating.md)

These notes describe this version. Migration guides keep the version numbers of the updates they explain.

### Highlights

- EldoUI works with a seamless world map addon: its map pins, menu switches and dungeon cards show on that map.
- "How do I get there?" lists the quickest way to a waypoint step by step, with flight times.
- City services remembers the trainers, vendors and other services you visit, and /way nearest points at the closest one.
- Eldostar has 28 more community guides, and profession guides lead to the nearest gathering area for your level.
- A new Range bar names how far your target is, and the swing bars mark the auto shot and seal windows.
- Photo mode hides the interface for clean screenshots, and an Easy-to-read font makes every EldoUI text clearer.
- Kept addons for action bars, bags, battleground bars, whispers and swing timers take the layout's own spots.

### Setup and profiles

#### New

- The setup's "Addons you already use" step recommends keeping a seamless world map addon for the world map, so Finish leaves it running. Without one, the Maps options name the one EldoUI works with.

#### Improved

- Copy or share your key map and hidden or locked frames as separate profile parts, and All frame positions now includes the places you set in Controller Mode.
- The Overview page has a Details tab that says where your setup comes from: the frames you moved yourself, even after a layout change, styles that are not the layout's, and the accent color. For the skin and each of its parts it shows the one you picked and the one in use.
- The Full UI amount turns on tools that stay out of sight until they matter: dungeon run tracking in dungeons and raids, and the Enemy Spotter while hostile players are near. The UI amount page says when each one shows.
- Running the setup again lets you open any step from the side list and go straight to the review from the footer, and the UI scale step has Keep my scale to undo a preview.

### Layouts and move mode

#### Improved

- Frames snap with the layout's spacing and new attachments use the standard gap. The default grid spacing is 8. Hold Alt for flush edges or Alt+Shift to place freely.

### Unit frames

#### New

- The target and focus frames mark an enemy's buffs you can remove with Purge, Dispel Magic, Tranquilizing Shot or your felhunter, in the same colors as the nameplates.

#### Improved

- Reapplying Classic frames keeps the current portrait types for the player, target, pet and target of target.
- Changing only buff or debuff spacing keeps the icons already shown, where the game's layout allows it.

### Group frames

#### New

- Party frames can show each member's cast bar with the spell icon and the time left, and a shield on casts that cannot be interrupted. Turn on Cast bar in the party section.
- Healers can tick the raid groups they heal, and the other groups fade or hide. A key you pick shows the faded groups at full strength while you hold it.
- Battlegrounds can use a raid tab of your choice, such as Large raid, whatever the size of the raid. The switch waits until combat ends.
- A click-cast binding can act on all units, only friends or only enemies, so one click can heal a friend and attack an enemy. Cast on mouse press makes mouse bindings act on the press, and frames other addons offer for click casting get your bindings too.
- Click casting can resurrect a dead member out of combat with your plain left click, when you turn on Resurrect dead members on the Click Casting page.
- A watch list column beside the main tanks shows the players you add from their right-click menu, such as a second tank, and can also be shown on its own. Members can get a short name from the same menu, which the group frames show instead of the character name.
- Spell marks show your own heal-over-time and shield spells as small squares or icons on the party and raid frames, each on its own spot and in its own color, in combat too. Up to six marks, with a starting set for priests, druids, paladins and shamans.
- The blessing plan has tabs for priests, mages and druids, who plan Fortitude, Shadow Protection, Divine Spirit, Arcane Intellect and Mark of the Wild per raid group and send or post the plan like paladins. Each player sees their groups in chat and on the buff reminder.

#### Fixed

- A buff or debuff row can recover outside combat if WoW cannot create it, without duplicating the other rows.
- Party targets and party pets can show as columns beside the party frames, each on the same row as its owner, and party pets no longer show twice.

### Nameplates

#### Fixed

- Threat colors and the threat border follow one rule on every style: they show in a group only, so solo play no longer marks every mob that attacks you. Turn on Threat also when solo on the Effects tab to see them alone too.
- Players' plates keep their dark outline again. The class color border is now off by default, and when you turn it on it only appears where the bar is not already in the class color, so a class-colored bar never blends into its own edge.

### Action bars

#### Improved

- With Tint the keybind, Color-blind safe colors and Shape marks on, EldoUI's buttons get a thin outline while the target is out of range, so range never depends on color alone.

### Talents and spells

#### New

- In the Training window, a click on a spell that a class quest teaches opens that quest in the Journal.

#### Improved

- Talent Planner accepts one completed linked talent when the game offers alternative prerequisites, so valid paths can continue.

### Auras and cooldowns

#### New

- Aura Groups has a crowd-control example for Mages, Rogues, Hunters, Priests, Druids, Warlocks and Paladins: your Polymorph, Sap, trap, Shackle, Banish and the like on your focus, with the time left and a warning sound when it breaks or runs out.

### Combat

#### New

- In Arathi Basin the expected-winner bar adds how many bases your side needs to hold to win from the current score, such as "hold 3 bases". Turn it off with Bases to win on the Battleground Timers page.
- Swing bars mark the auto shot window for Hunters, the last half second of each shot when moving delays it, sized from the shot time the game reports. Paladins can turn on a seal window on the main-hand bar.
- EldoUI's own swing bars can turn yellow while Heroic Strike, Cleave, Maul or Raptor Strike waits for the next swing, say "Out of range" next to the hand, show the weapon speed, and show only while swinging.
- A new Range bar (off by default) names how far your target is in bands your own spells set, such as melee, Charge or Frostbolt, and for Hunters the dead zone and Auto Shot range. It shows Unknown when the game gives no answer.

#### Improved

- Battleground Timers can record a short history of outdoor objective changes on request.
- Cooldown displays link Heroic Strike, Shield Bash and Pummel ranks by spell ID, including lower ranks kept on action bars.

#### Fixed

- The Darkspear Islands win estimate recognizes the normal score increase when one team holds all four bases.
- Saving or undoing a fitted swing bar position needs a profile that only the current character uses.
- Battleground Timers read Arathi Basin and Alterac Valley base states from the game's map icons, so a base retaken by the other side restarts its capture bar in their color instead of stopping.
- Alterac Valley tower and graveyard bars count down the 5 minutes an assault takes on WoW: Forever.

### Info Bar

#### New

- The gold tooltip shows the gold of your sold auctions on its way to the mailbox, after the auction house's cut, with when it arrives, until the mail comes in. The gold text can add it too, and the Alts window's character tooltip lists it.
- A World buffs block lists your world buffs and when each last dropped on your realm and layer, as you saw it. It can warn you a few seconds before a buff lands and send your times to guild members using EldoUI.
- The World buffs block marks the Songflowers you picked on the Felwood map and says where the Darkmoon Faire is.

#### Improved

- The Reputation datatext can show the reputation you gained this session and its pace per hour instead of the progress (Info Bar > Reputation text).
- The reputation bar and the Reputation block name the next reward of the watched faction, the standing it needs and the reputation still to go.

#### Fixed

- Weapon skill keeps its last readable value while skill information is unavailable.

### Chat

#### New

- An account ignore list hides a player's whispers, say, yell, emotes and channel lines on all your characters: right-click them and pick Ignore on all characters, or type /eui ignore Name-Realm. An entry keeps a reason and can end after 30 or 90 days.

#### Improved

- The Group board can read channels players made, such as World, and show the groups from your last group finder search in the same list.
- Right-click a Group board listing to whisper, look up, invite or note the poster.

#### Fixed

- Instant Messages can open after login when the installed whisper addon is turned off in its own settings.
- Fixed errors when typing in chat, using the emoji picker search, or choosing emoji suggestions in restricted content.
- The emoji button keeps the chat box's spacing when the game withholds its layout.
- Chat edit boxes can still open and recover their background when the game withholds its layers or textures.
- The optional jump to the newest line and automatic scrolling wait for readable scroll information.
- Chat and Instant Messages keep the game's line visible when its event information or styling is protected.
- Shift-clicking links ignores links that the game withholds. Readable links still go to the focused field.

### Tooltips

#### New

- The disenchant value covers green, blue and purple items of every WoW: Forever item level, marked "about" where the odds are estimated. After 20 of your own disenchants in a band your results set the value, and Shift lists them with your characters who enchant.
- Items you have seen at a vendor show "Vendor sells" with the cheapest price and zone; Shift adds the vendor and limited stock, and costs in items or currency are named. Black Lotus and Arcane Crystal show the Powderfuse Port price as "about" until you visit.
- A WoW: Forever dungeon boss's tooltip lists the drops your characters saw from it that matter to you, marked as seen, after a kill where the game showed which creature it is.

#### Improved

- Reagent tips use each character's own recorded recipe color when available.
- Reagent and crafter tips include recipes recorded on characters within your Alts scope.

### Bags and loot

#### New

- The Auction House's Quick Sell warns when you post above what a vendor charges for the item, and Shopping List results above that price are marked "Vendor sells for less".
- The roll window names the item being rolled for, tags soft reservers and TMB entries, and can count a /roll 99 as off-spec after every 1-100 roll; the master loot menu offers the round's winner first.
- Raid Loot matches reserves typed without accents or with a realm to the right group member, and its Reserves page counts the group members without a reserve, with a click to post their names.
- A gold ledger in the Alts window: the Gold tab's Ledger view lists where your gold came from and went (looted coin, quests, vendors, repairs, training, flights, the auction house, mail, trades) per session, day, week, month or all time; the Gold datatext tooltip shows the split.
- A Profession Bar (Profession Planner options, off by default) has one button per profession you know and its tools, such as Smelting and Disenchant, with your skill and recipe cooldown on each; it sits just above the Fishing bar in every layout.
- A rare drop hunt for any item (item menu, item page or item check): it counts your attempts from corpses, chests, catches and containers that can give it, shows how many players would have it by now, and closes with the count when it drops.

#### Improved

- With Color-blind safe colors and Shape marks on, the loot window and the guild bank show the same quality shapes as your bags: a circle for Uncommon, a square for Rare and a triangle for Epic, where the slot has room.

#### Fixed

- If the loot item or its recipient changes while the master loot menu is open, the old confirmation expires.
- Item comparisons drop old requests for items that never load during a long session.
- Stack counts show on EldoUI's guild bank slots again.

### Journal

#### New

- Share the quest giver places you found as a string, import a friend's list, and see imported places marked on the map and in Zone Quests.
- Optionally exchange recorded quest giver places with guild members who turn on sharing too, by addon messages outside combat and instances.
- Recipe pages remember readable offers from profession trainers you visit, with known prices, skill requirements and required abilities, and say how to add a source the data does not list.
- Look up the reagents and learning rank for twelve starter Camp recipes, including the faction banners and the Lodestone, and six more gathering camp recipes.
- Ask about new quests (or /eui journey census) asks the game for the title and level of the quests your Eldostar guide and quest-starting items name that the data does not know, and notes them for Report new content.
- A boss's page has an Abilities view: the spells you have seen that boss cast, most seen first, with the game's own spell tooltip. It shows out of combat only, with no timers or guesses.
- A WoW: Forever dungeon page offers "Send what you saw" while your characters have seen its bosses drop more than EldoUI knows: one block for a journal-data report. Drops players sent in show as "Seen by players", apart from your own.
- Everyday quests show their objectives and objective text in the Journal before you take them, with the creatures to kill and who drops the items to bring. Quest Starter Drops covers more letters and deeds, such as the Westfall Deed.
- Database > Mobs lists the Forever beasts a Hunter has seen, under the Tameable filter and their own family such as Fox, with a pin where you saw them.

#### Improved

- The Onyxia attunement follows the WoW: Forever route, and dungeon keys link to the doors they open.
- A dungeon or raid page's header lists what you still miss to go in, such as an attunement or a key, and names the group members who shared that they hold the key.
- The Loot Guide settings page is shorter: row size, see-through and sounds sit in one Window look gear, opening on the dungeon you are in sits in the Open on gear, and the rare drop hunt settings sit in the Hunt tracker gear.
- Reaching a reputation standing that opens rewards shows an alert with how many rewards are now available and a button to see them. Loot Guide settings can turn it off.
- Door keys on the Attunements tab show where to get them: the boss that drops a key, the chest that holds one or the quest chain that gives it. A dungeon's Access tab names the group members who shared that they hold its key.
- The Lost Dwarves and Edge of Madness use their in-game encounter names and positions in the boss list.
- Barrow Deeps shows the announced access areas in its Access tab.
- Profession buttons show the Journal icon when the profession's artwork is unavailable.
- Cinder's entry in The Shaper's Terrace explains how to make the boss appear.
- Active collection quests can show a known enemy source alongside the objective in the quest log.

#### Fixed

- The item Database opens normally and can switch between all items and those changed in WoW: Forever.
- Crafting leaves out older recipes whose recipe or result is no longer in the current WoW: Forever client.
- Recipe titles and faction labels make room for larger text sizes.
- Quest chains keep their known steps when the game withholds part of the list.
- The fishing journal keeps recording new catches when older catch counts are damaged.
- Recipe lists and details hold their place when bag contents or recipe data update.
- Item cards keep their readable details when the game withholds a link, quality, or icon.

### Leveling and quests

#### New

- Eldostar can suggest your Hearthstone when the next guide stop is close to your inn and far from you.
- Quests new in WoW: Forever that no data knows yet still get Eldostar's arrow while they are in your log: to where the game marks the objectives, and to the turn-in once the quest is done, in any zone.
- Eldostar's arrow finds more guide goals: an item to collect leads to the nearest camp of what drops it, a kill goal to the creatures the quest asks for, and a quest with one open objective to the game's quest marker. The goal's tooltip names the best dropper and its chance.
- Hover a quest in the quest log to see its XP and share of your level, how far away it is, and marks for elite, group, gray and too-hard quests. Hardcore characters see the marks first. Turn it off with Show quest value under Quest Marks.
- Eldostar has the newest community guides, 28 more than before. Profession guides lead to the nearest gathering area for your level and side, ask which specialization or way you take and follow your pick, and a step can be finished one of several ways.
- A class quest of your class and race that you are old enough for and haven't done now waits in the Reminders until you know the spell it teaches. Click it to open the quest in the Journal; Shift-click hides that one quest.

#### Improved

- Every camp feature names the profession that builds it, and Scarce Herb Seeds name the camp features they are used at.
- Eldostar reads more of the community guides: level ranges per faction, the guide's own notes, chosen fishing spots, and profession steps that let you gather or buy a material.

### Map and minimap

#### New

- Zone Info names WoW: Forever's new areas inside old zones whose level differs from the zone, such as Gloomrise in Mulgore, in the world map tooltip and in the zone toast when you walk in.
- Zone Info can write each zone's level range on the continent maps in the colors for your level, and can leave out zones far above or below you.
- /way nearest points at the nearest inn, repair vendor, banker, auctioneer, stable master, class trainer or profession trainer of your side, also from the arrow's Nearest menu, and the guide's steps to visit a vendor, train or make the nearest inn your home now get the arrow.
- City services shows food and goods vendors, mailboxes, battlemasters, spirit healers and meeting stones, each with its own tick, and spirit healers show while you are a ghost even with their tick off. /way nearest finds them too.
- Quest givers can show on the minimap too, for the zone you stand in, in the same look as on the world map. Far givers sit on the minimap's edge only when you ask for it, and a giver fades while you stand on it.
- Gathering keeps one pin where rare and common veins take turns, such as silver at a tin vein, and its tooltip names both. Tidy nodes joins pins already stored on one spot, and stacked pins list each other in one tooltip.
- The flight timer shows an estimated time on your first flight of a route, worked out from the game's own flight path. Learned times stay apart for the Alliance and Horde flight masters of one town and survive a client language change.
- Transport Maps lists where a flight master flies, with estimated times, before you have opened it, and counts how many of a continent's flight masters you know.
- Gathering can plan a route: right-click a node on the world map to draw one short loop through every matching node of the zone, also on the minimap. Routes are saved by name, can be hidden, renamed, deleted and shared, and the parts you have passed fade.
- Gathering can show where herbs, ore veins, common chests and fishing pools spawn before you have found them, drawn lighter than your own finds, from the Loot Guide's data.
- The zone map (Shift+M) can follow you: it keeps you in the middle, zoomed in to a small, medium or large area, and shows the whole zone again in a capital. It can also show EldoUI's waypoints, map notes, gathering nodes, quest givers and transport pins, with their own size.
- On the minimap, City services leaves repair, mailboxes, trainers, vendors and the other town services the game can track to the game's own tracking, so no second icon sits on top of the game's. A new tick draws EldoUI's pins for a kind whose tracking you switched off.
- City services remembers the trainers, vendors, bankers, flight masters, mailboxes and inns you visit and shows them as seen by you, which covers WoW: Forever's new towns. An NPC found far from its old spot is marked as moved, and the list can be exported and imported.
- With a seamless world map addon installed, EldoUI leaves the world map's window, look, coordinates, fading and unexplored areas to it. The flight map, the zone map and EldoUI's map pins stay, and the Other addons page lets you pick EldoUI's world map again.
- On a seamless world map, EldoUI's map pins (notes, city services, gathering spots, flight masters and boats, waypoints and quest givers) show in every zone in view, not only the zone in the middle.
- A seamless world map's own menu gets an EldoUI section with a switch for all of EldoUI's map pins and one for each pin group. They change the same settings as EldoUI's map pin menu.
- A seamless world map's dungeon and raid cards get an EldoUI part: your lockout with the time to its reset, your instance entries this hour, and the raid's attunement state.
- A flight master's tooltip and the Routes tab of Transport Maps list every place it flies to, with the time and the price, even before you have opened its flight map. Destinations you have not discovered yet are grayed and marked, and the price can be turned off.
- "How do I get there?" on a transport pin or a waypoint lists the quickest way from where you stand, step by step with times, using your flight masters, ships, zeppelins, the tram, portals and your Hearthstone. A click sets a waypoint on the first stop.
- Objective spots mark where the quests in your log can be done: the camps of the creatures to kill, the objects to use and the creatures that drop what you need, one color per quest, on the world map and the minimap. A finished quest shows where to hand it in.
- With a gamepad, moving the world map cursor over an EldoUI pin (map notes, waypoints, transport, gathering and the rest) shows its tooltip, as hovering does with the mouse.
- Once you ride a boat or zeppelin away from its dock, its dock tooltips count down to the next departures for the rest of the session, and the route you ask for uses its crossing time. Crossings you sail replace the estimate.
- Inside a Classic dungeon or raid that names its rooms, the dungeon map opens on the floor of the room you are in, picked from the room name the game shows.
- On the dungeon map inside a dungeon or raid, each boss skull carries the boss's name, turns gray once you killed it this lockout, and opens the boss in the Journal on a click. The foot of the map names the room you are in.
- All nine of WoW: Forever's own dungeons have a dungeon map, drawn from the game's own minimap pictures, with the boss list beside it, in the Loot Guide and on the world map inside. The Hall of Thanes and Alcaz Prison show the pictures of their halls.

#### Improved

- Zone Info gives the same fishing totals as the catch journal for older catches.

#### Fixed

- The standard fishing bobber and tooltips left over from a loading screen no longer create fishing pool markers, and unreadable object tooltips are ignored.
- Map shortcuts and EldoUI's waypoint pins wait while the game keeps the world map locked, and work again on a fresh click once it is free. If the game declines a pin, EldoUI says where the place is instead, and a Journal camp keeps its pin and selection.
- Opening the world map draws EldoUI's pin overlays once instead of twice.
- The catch journal keeps the zone total visible when older catches have fewer recorded locations. Zone Info uses that same total.
- The zone tooltip returns when the game makes the zone details available again.

### Windows and skins

#### New

- Hovering the missing-enchant mark on the character window lists the best Enchanting enchants for that slot by your item score, with the ones new to WoW: Forever marked.

### Notifications

#### Improved

- The Quiet preset explains when it holds toasts, which sounds it mutes, and how many toasts it shows at once.

### Other addons

#### New

- A kept action bar addon's first five bars and its pet, stance, bag and menu bars take the layout's bar spots, and its progress bar takes the experience bar.
- A kept swing timer addon's target swing bar takes the off hand row, under your own swing bar.
- A kept bag addon with separate bag and bank windows opens them on the layout's bag and bank corners.
- A kept battleground bar addon's capture and score bars hang from the layout's battleground bar spot.
- A kept whisper window addon opens its windows on the layout's whisper dock.

#### Improved

- A standalone profession shopping list can use EldoUI's Shopping List spot while its own position is at the default.
- Stand Back can hide EldoUI's reputation bar while an action bar addon shows its own, and follows the XP or reputation view that addon really shows, so choosing Gold there keeps EldoUI's progress bars.
- The compatibility list recognizes another current loot browser beside the Journal.

#### Fixed

- Boss timer stacks that grow upward start at the lower edge of their space when the bar height is known.
- Roll bars from the loot addon keep their layout spot after you change its settings while the bars are open.
- Turning off layout fit keeps a newly reopened window at its own position and scale.

### Options

#### Improved

- The largest settings pages show the common choices first: action bar paging, Blizzard combat messages, group-frame boss aura details and Blizzard frame scaling each open in their own section, and the nameplates' eight specialized colors sit under More settings.
- The Group Finder settings explain the age and saved-instance filters and show which ones need the filter bar.

### Performance

#### Improved

- The neutral auction house keeps large price histories between visits and packs them at logout.

### General

#### New

- Quality of Life can mute town bells, spell fizzles, zeppelins, ships, horse footsteps and the ready check sound, each with its own switch, next to your own list of sound IDs.
- Raid Tools can save the raid groups under a name and restore them later, or sort the raid by role: tanks first, healers spread, or melee and casters apart. A preview shows who moves; nobody moves until you click Move. Turn on the Groups button in Raid Tools, or type /eui groups.
- Dungeon runs in the instance log and My Adventure show the bosses killed out of the dungeon's total, such as 3/7 bosses, and mark a full clear; a wing of Scarlet Monastery, Dire Maul, Stratholme or Blackrock Spire counts its own bosses.
- Quality of Life can bring your companion pet back after you die, fly or pass a loading screen, once you are out of combat and outside instances; a pet you put away stays away. Off by default.
- Photo mode hides the interface, nameplates and floating names until you press Esc, and a new key binding takes one screenshot without them: /eui photo, the General page or the game's Key Bindings under EldoUI. Combat brings everything back at once.
- Accessibility can read EldoUI's own alerts and new reminders aloud with the game's text-to-speech voice, one line at a time and never over a chat line the game is reading. Chat and combat numbers are never read.
- General > Accessibility has an Easy-to-read font switch: every EldoUI text uses a font made for legibility, with clear differences between similar letters and numbers. The Large text and Everything presets turn it on; off puts back your font.

#### Improved

- Group Finder listing details respond to hover while clicks still reach the game's listing.
- The raid note editor keeps saved notes by name for the whole account, and can post the note in group chat for players without EldoUI after showing the line count.
- Raid notes show group members' names in their class color, Only my lines shows just the lines that name you or your role, and the note window can fade or hide in combat.
- Click a member in the summon list to target them for the ritual; the list names helpers standing near you, shows when another warlock on EldoUI is already summoning someone, opens for warlocks when a member asks, and can close once everyone arrived.
- Battlegrounds in the instance log record the Rank Points, marks and battleground reputation each match gave, and the end-of-match line says when you reached this week's rank cap. The PvP tab shows this week's matches, wins, honor, marks and Rank Points against the cap.
- Group Finder keeps its filters on screen when large text leaves little space around the browse window.

#### Fixed

- The fishing chat log shows older zone totals and usable spot details even when part of the saved history is missing.
- A fishing right-click pair starts fresh after pausing, entering combat, or changing fishing controls.
- Group Finder filters leave listings visible when the game withholds their group or role details.
- Group Finder clears the previous count while the game searches or reports a search error.

### Classes

#### New

- **Druid:** Talent Planner has suggested paths for Feral leveling with Bear abilities at hand, Feral dungeon tanking, Restoration dungeon healing and a Balance raid build.
- **Hunter:** WoW: Forever's new beasts, such as the Fox on Zephras Isle, count on the Pet abilities tab: a beast you point at is remembered, so a Fox rank shows "Learn by taming" with the beasts you saw and a map pin, and a pet you tame from one records its ranks.
- **Hunter:** Talent Planner has suggested paths for Beast Mastery leveling from level 10 to 60 and a Marksmanship farming build with travel and pet support.
- **Mage:** A scroll you decipher shows the Comprehension it needs next to your own rank, and Study's hourly cooldown is saved per mage: the Agenda says when Study is ready, and the Profession Planner lists it with your other cooldowns.
- **Mage:** Talent Planner has suggested paths for Frost leveling, with tools for keeping distance, and a Fire raid build around Scorch and Combustion.
- **Paladin:** Blessing plan squares count the members of that class still missing the planned blessing, out of combat, with the shortest time left in the tooltip.
- **Paladin:** Talent Planner has suggested paths for two-handed Retribution leveling, Holy and Protection dungeon builds, and a Holy PvP build.
- **Priest:** Talent Planner has suggested paths for Shadow leveling and Holy dungeon healing.
- **Rogue:** Talent Planner has suggested paths for Combat leveling and an Assassination dungeon build with two daggers.
- **Shaman:** Talent Planner has suggested paths for Enhancement leveling, Restoration dungeon healing and an Elemental raid build.
- **Warlock:** Talent Planner has suggested paths for Affliction leveling and a Demonology solo build around the Voidwalker.
- **Warrior:** Talent Planner has suggested paths for two-handed Arms leveling and PvP, and a Protection dungeon tank build.
