# Scroundle

> **Personal project:** I work on this in my spare time and use AI tools to
> help with development. Updates follow my own schedule, so they may be
> irregular or stop altogether.

### A small, offline Scoundrel game

Scroundle is a browser game based on the solo card game Scoundrel. I made this so that I can play my favorite card game without a deck of cards. It uses a
standard deck to make a dungeon of monsters, weapons, and potions. Each room
deals four cards. Choose three to resolve and leave one for the next room.
Try to get through the deck without running out of health.

It runs directly in your browser. You do not need an account, a server, or an
internet connection.

![Scroundle gameplay preview](assets/scroundle-preview.png)

## At a glance

- The 44-card deck has 26 monsters, 9 weapons, and 9 potions.
- Resolve three cards in each room and carry the fourth into the next room.
- Fight barehanded or use a weapon to reduce damage. Royal monsters show their
  base damage on the card.
- Start with 20 health. Health cannot exceed 20, and only one potion heals per
  room.
- The opening room always includes a weapon or has no more than 20 total
  monster damage.
- Clear the dungeon to win. Your remaining health is your score.

## Play

Open [`index.html`](index.html) in a modern browser. Choose a room card to
resolve it. When you select a monster, choose whether to fight barehanded or
use an eligible weapon. Click × to cancel the attack and leave the card in the
room. Use **Full screen** to fill the window. **Settings** shows the app
version (**2.2.3**).

## Rules

Scroundle is a solo dungeon crawl based on Scoundrel. Here are the rules used
in this build.

### Goal and deck

Survive the dungeon. Start with **20 health**; health cannot go above 20.

Use a standard deck and remove the jokers, the red face cards (Jacks, Queens,
and Kings of hearts and diamonds), and the red Aces. Shuffle the remaining
**44 cards**:

- **Spades and clubs:** monsters, valued 2–14. Number cards use their printed
  value; Jack = 11, Queen = 12, King = 13, Ace = 14.
- **Diamonds:** weapons, valued 2–10.
- **Hearts:** healing potions, valued 2–10.

### Rooms and turns

1. Reveal four cards to make a room.
2. Resolve **three** cards, in any order. The fourth stays in the room and
   carries into the next room, where three new cards are added.
3. Instead of facing the room, you may flee: put all four cards on the bottom
   of the dungeon deck, then reveal a new room. You cannot flee from two rooms
   in a row.

When the dungeon deck is empty, keep resolving the cards left in the final room
until none remain. The opening room is protected: it always contains a weapon,
or the total value of its monsters is no more than your starting 20 health.

### Monsters, weapons, and potions

- **Monsters (spades and clubs):** Defeat each monster when you resolve it.
  Barehanded, you lose health equal to its full value.
- **Weapons (diamonds):** Equipping a weapon replaces your previous weapon.
  With an eligible weapon, damage is `max(0, monster value − weapon value)`.
  Its first attack may target any monster. After that, it can only be used
  against monsters valued **at or below** the last monster it defeated. This
  build uses an inclusive limit; the official rules use a stricter one.
  If a monster is not eligible for your weapon, you can still fight it
  barehanded.
- **Potions (hearts):** A potion restores health up to the 20-point maximum.
  You can benefit from only one potion per room; any additional potion you
  resolve in that room is discarded without healing.

### Winning and losing

- **Win:** Clear the dungeon while alive. Your remaining health is your score.
- **Lose:** If health reaches zero or less, the run ends. Your score is the
  negative total value of the monsters still left in the dungeon and room.

[Read the official Scoundrel rules (PDF)](http://stfj.net/art/2011/Scoundrel.pdf).

## Future roadmap

This version is an offline browser prototype that needs no build step or
external dependencies. Possible future additions include native `.exe`
packaging, more dungeon skins and wallpapers, and optional music.
