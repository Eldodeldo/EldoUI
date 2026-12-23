# Current release

<!-- eldoui:release-docs 0.8.0001 -->

EldoUI **0.8.0001**, 2026-12-23.

[Download this version](https://github.com/Eldodeldo/EldoUI/releases/tag/v0.8.0001) · [All changes](https://github.com/Eldodeldo/EldoUI/blob/v0.8.0001/CHANGELOG.md) · [Updating](updating.md)

These notes describe this version. Migration guides keep the version numbers of the updates they explain.

### Unit frames

#### Fixed

- The edges of removable buffs on the target and focus frames no longer raise errors in combat when the game locks an aura button.
- Buffs you can remove are marked as soon as you learn the spell or summon the pet for it, also when a cast bar shows your own interrupt.

### Auras and cooldowns

#### Fixed

- EldoUI's aura engine starts again when your own aura addon is switched off for the character. Before, /eui wa could stay on "Your auras are loading" forever.
- Picking EldoUI's aura engine on the Other addons page or in the setup turns it on and brings a copy of your auras along.
- Aura Packs shows your auras as soon as they are loaded, without closing the window first, and says so when a reload is needed.

### Map and minimap

#### Fixed

- The Map Notes button on the world map keeps clear of other addons' wide buttons, texts and docked panels.

### Windows and skins

#### Fixed

- Open all in the mailbox empties every letter with one click. It waits for the server after each letter instead of stopping on a slow answer, and a unique item you already carry no longer ends it.
- Open all takes the gold when your bags are full, fills up stacks that have room, and fetches the letters the mailbox did not show yet.
- Another addon's tab in the auction house no longer covers EldoUI's tabs, and its page no longer shows through EldoUI's.
- Prices in the auction house lists end clear of the scroll bar.
- EldoUI's panels beside the spellbook, trainers, mailbox, vendor, trade and character windows make room for the panels, tabs and buttons other addons place there.

### Other addons

#### Fixed

- Repairs, selling gray items, the camera distance, the chat copy button and battleground bars no longer run twice when another addon already does them, and the Other addons page knows more addons made for Forever.

### General

#### Fixed

- Imported auras and other addons can no longer change your settings through EldoUI's unit frames, group frames, action bars, class resources and experience bars.
