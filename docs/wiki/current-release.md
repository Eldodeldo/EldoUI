# Current release

<!-- eldoui:release-docs 0.8.0000 -->

EldoUI **0.8.0000**, 2026-12-22.

[Download this version](https://github.com/Eldodeldo/EldoUI/releases/tag/v0.8.0000) · [All changes](https://github.com/Eldodeldo/EldoUI/blob/v0.8.0000/CHANGELOG.md) · [Updating](updating.md)

These notes describe this version. Migration guides keep the version numbers of the updates they explain.

### Highlights

- Type /eui wa for Aura Packs, which shows the auras and packs players share as strings with an engine of EldoUI's own.
- EldoUI runs beside the aura addon you already have, beside FojjiCore and beside AnoUI, and steps aside only where they do the same job.
- Flight Games can be played with others: open a table, invite players who have EldoUI and start the game for everyone at once.
- New games: Tavern Pool, Higher or Lower, Quick Trials and Quick Sketch, where one draws and the others guess.
- Every item in a group roll gets its roll window right away, also when several drop at once.
- The loot feed has a new look, Side cards, for loot, money, experience, reputation and honor.
- Fading frames, hidden action bars and the experience bar do less work while you fight.
- This update adds new folders, so close the game before you install it and start it again afterwards.

### Action bars

#### Fixed

- With icons gray while on cooldown, an icon gets its color back as soon as its cooldown runs out.

### Auras and cooldowns

#### New

- Aura Packs: import the auras and packs players share as strings, and show them in EldoUI without another addon. Type /eui wa and turn on the aura engine; it takes one reload.
- Paste a string to see what is in it before you add it: its icons, how many auras it holds, whether it works in this game and what it needs. Nothing in it runs before you import it.
- Paste an aura string in EldoUI's import window too, alone or with a whole UI pack. It opens in Aura Packs.
- Every aura and pack has a card with its icons, a switch, its editor and its updates. The full editor opens with /eui wa edit.
- New versions of your auras on Wago show under Updates when EldoUI Updater looks for them. You see what changed in its code before you accept it, and the pack's menu can undo the last update.
- Five styles for the Aura Packs window, with large or small cards and what comes first: by name, in use now or with an update.
- Move mode shows your auras together with the rest of your UI. Drag a pack, or pick one part of it from the Auras list. The place is saved in the aura itself.
- An Auras button in the game menu (Esc) opens your auras. You can hide it under Aura Packs.
- Already have an aura addon? EldoUI works through it and leaves its own engine off. You can also bring your auras along to EldoUI, and go back again.
- Packs made for FojjiCore or AnoUI work with EldoUI's aura engine and beside your own aura addon. The import says which of them a pack needs.

### Bags and loot

#### New

- The loot feed has a new look, Side cards: slim cards at the side with a large icon, the name and the amount for loot, money, experience, reputation, honor and more. Pick it under Loot, Toasts and feed.

#### Fixed

- The Farming bar shows its second and third row again, so the item value and its rate per hour are on the bar and follow along while you farm.
- When several items go up for a group roll at once, every one gets its roll window right away. A roll no longer stays hidden until you reload.
- With the loot roll spot low on the screen, the list of rolls moves up as far as it needs, so no roll ends up below the edge.
- After a pull with several corpses, each roll bar shows the winner of its own item.
- The bag bar stays in its place when you point at a vendor or carry an item on the cursor. Until now the bags could jump to another spot and stay there until Edit Mode was opened and closed.

### Performance

#### Improved

- Action buttons on a hidden bar no longer do any work, and are up to date the moment the bar shows.
- Frames that fade or show on mouse over cost much less while you stand, move and fight.
- Experience and reputation bars only write the new numbers when you gain experience, reputation or quest progress, instead of being placed again.
- Quest progress is read once for the attunement list when the game sends many updates in a row.
- Moving the mouse over a crowd no longer asks the map where you stand each time for the boat and zeppelin clock.
- Texts that already have the right font are left alone when a frame is laid out again.

### General

#### New

- This update adds new folders to EldoUI. Close the game before you install it, and start it again afterwards. A reload is not enough.
- EldoUI runs beside AnoUI: a part of EldoUI steps aside only while AnoUI's own part for the same job is on. Keep only its player frame for its class packs, and EldoUI draws the rest.
- Flight Games: play with others. Open a table, invite players who have EldoUI from a list, by name or from their menu, and start the game for everyone at once.
- WoW Trivia, Which Spell? and Where Is It? run as rounds for two to ten players: everyone gets the same question, a quick right answer is worth more, and the scoreboard stands beside the game.
- Chess, Checkers, Reversi, Mill, Four in a Row, Five Stones, Stone Pits, Fence the Pens, Sea Battle and Dice Duel can be played against another player. Each sees the board from their own side, and Chess, Checkers and Mill let you offer a draw.
- The arcade, puzzle, card and word games can be raced by two to ten players: everyone starts the same game with the same luck, and the scoreboard follows along. A race never touches your saved games or best scores.
- New game: Tavern Pool. Four balls each and a golden one on a small table, against the computer on two levels or another player.
- New game: Higher or Lower. Guess the next card and keep the run going, alone or as a knockout where the last one in wins.
- New game: Quick Trials. Ten short trials of hand, eye and mind, a few seconds each, for the best total alone or against others.
- New game: Quick Sketch. One draws, the others type what it is, and the turn goes round. More than 150 words of the game's world, with guesses in English or Danish. Everyone sits in one party or raid.
- The daily round of WoW Trivia shows how your guild did, today and over the last seven days. Your own rounds are only shared when you turn it on.
- Watch a quiz round with others: the host can let guests look on, and someone who comes after the start watches until the next round.
- An invite to a game is a small card with Join and No thanks. You choose who may invite you, and none shows in combat, in PvP matches or on Do Not Disturb.

#### Fixed

- An EldoUI window you open again while it is still closing now stays open.

### Classes

#### Improved

- **Druid:** Changing form lays the resource bars out once instead of three times.
