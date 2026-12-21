# Current release

<!-- eldoui:release-docs 0.7.4005 -->

EldoUI **0.7.4005**, 2026-12-21.

[Download this version](https://github.com/Eldodeldo/EldoUI/releases/tag/v0.7.4005) · [All changes](https://github.com/Eldodeldo/EldoUI/blob/v0.7.4005/CHANGELOG.md) · [Updating](updating.md)

These notes describe this version. Migration guides keep the version numbers of the updates they explain.

### Highlights

- The auction house has a new Upgrades tab with cheap gear upgrades for your characters on the realm, a suggested set with its cost and your wishlist, one click from Blizzard's buy screen.
- The full scan keeps a price for each random bonus of a gear piece and also reads a full scan another addon started.
- EldoUI steps aside part by part when another addon already does the same job, and the Other addons page lets you choose for each part.
- Windows no longer jump between two spots when another addon also moves Blizzard's windows.
- The larger styles of chat, quest list, combat text and other frames no longer cover their neighbors in the built-in layouts.
- A setting that needs a reload asks for it right after the change, not only when the settings close.

### Layouts and move mode

#### Fixed

- In every built-in layout, the larger styles of the chat, quest list, combat text, finder, status bars, party frames and a dozen other frames no longer cover their neighbor: that neighbor, or the frame itself, steps aside while the style is on.
- With the finder's Top bar or Large style on, the waypoint arrow and its coordinates move up together above the finder instead of sitting under it.

### Unit frames

#### Fixed

- The target and focus frames no longer raise an error in combat while they mark an enemy's removable buffs, and the marks come back once combat ends.

### Action bars

#### Fixed

- In the Close Combat layout at 1920x1200, Action Bar 7 no longer covers the consumables bar.

### Auras and cooldowns

#### Fixed

- The Cooldown Manager no longer shows another spell's keybinding on a cooldown when two unrelated spells have the same name in your game language.

### Combat

#### Fixed

- "Numbers over targets too" for Blizzard's combat text now says it needs a relog, since a reload does not apply it.
- EldoUI's scrolling combat text steps aside for the combat text addon made for WoW: Forever, so the text never shows twice. A settings folder that only reads old profiles no longer counts as a combat text addon.

### Bags and loot

#### New

- The auction house has a new Upgrades tab: pick any of your characters on the realm, set a max price, and see the gear upgrades listed right now, a suggested piece for every slot with the cost of the set, and wishlist items, one click from Blizzard's buy screen.

#### Improved

- Item scores and upgrade arrows count the stats a random bonus adds, such as "of the Eagle", read from the item's own text when the game reports only the base item's stats.
- The auction house's full scan keeps a separate price for each random bonus of a gear piece, such as "of the Eagle" and "of the Bear", and also reads a full scan another addon started, so the game's 15-minute wait is not spent twice.

#### Fixed

- The Farming bar shows its whole line: what does not fit its width goes on a second row instead of being cut off, and its box shows in move mode next to the other on-screen frames.
- Tabs that other addons add to the auction house line up with EldoUI's tabs in the EldoUI look, and the row wraps to a second line when the window runs out of room.

### Map and minimap

#### Fixed

- The minimap button bin steps aside while another addon gathers the minimap buttons, so no button is split between two bins.

### Windows and skins

#### Fixed

- Windows no longer jump between two spots when another addon also moves Blizzard's windows. EldoUI leaves the windows that addon moves to it, keeps its own saved spots for later, and the Other addons page lets you pick.

### Other addons

#### Improved

- EldoUI steps aside, part by part, while another addon has the same part switched on: the flight bar, loot feed, faster auto loot, chat copy button, tooltip target line, low durability reminder and camera distance. Each part has its own choice on the Other addons page.

#### Fixed

- The damage meter's box in move mode takes the size of a newly picked integration style at once, also before the meter window shows, so the layout keeps the right room around it.
- The group finder's Browse page no longer shows two sets of filters and row buttons when another group finder addon is installed; moving and skinning the window stay.

### Options

#### Improved

- A setting that needs a reload asks for it right after you change it, and changing it back takes the question away. Later keeps it on the Reload UI count, and you are not asked twice. Under General you can choose to be asked when the settings close instead.

#### Fixed

- Turning a module off from the search finder, or the Loot Guide and My Adventure from their own commands, asks for a reload when that module needs one.

### Saved settings

#### Improved

- Restoring a backup, undoing a restore and putting a value back ask for a reload instead of telling you to type a command.
