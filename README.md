# Scroundle

> **Personal project:** This project was developed with help from AI tools.
> Updates are made on my own schedule, and development may slow down, pause, or
> stop at any time. There is no fixed release schedule.

### One deck. One dungeon. Make every card count.

Scroundle is a minimalist, single-player dungeon crawl built around a shuffled
deck of cards. Monsters stand between you and the exit; weapons can turn a bad
fight around, potions are scarce, and every room asks which danger you will
face now and which one you will leave waiting.

Designed for quick, thoughtful runs, Scroundle brings the classic Scoundrel
solitaire rules to a quiet, dungeon-inspired screen. It runs locally in your
browser—no account, server, or internet connection required.

![Scroundle gameplay preview](assets/scroundle-preview.png)

## Explore the dungeon

- **A familiar deck with a dangerous purpose.** The 44-card dungeon is built
  from black-suit monsters, diamond weapons, and heart potions.
- **Four cards. Three choices.** Face three cards in each room and leave one
  behind to carry forward into the next. Flee a room when you need to—but not
  twice in a row.
- **Fight on your terms.** Meet a monster barehanded or use an eligible weapon
  to reduce the damage. Royal monsters show their damage right on the card.
- **Make healing count.** Start with 20 health, never exceed the 20-point cap,
  and use at most one healing potion per room.
- **A fair first step.** The opening room is guaranteed to contain a weapon or
  have no more than 20 total monster damage.
- **A complete solo run.** Survive the dungeon to win; your remaining health is
  your score.

## Play

Open [`index.html`](index.html) in a modern browser. Choose a room card to
resolve it. When you select a monster, pick your attack—or use the × button to
back out and reconsider. Use **Full screen** for an immersive view. The
**Settings** popup currently shows the app version (**0.2.2**).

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
