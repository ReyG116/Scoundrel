# Scoundrel

> **Personal project:** Built in spare time with AI-assisted development.
> Updates and maintenance may be irregular.

An offline browser version of the solo dungeon-crawl card game **Scoundrel**.
Play directly from a local HTML file without an account, server, build step, or
internet connection.

![Scoundrel gameplay preview](assets/scroundle-preview.png)

## Overview

Scoundrel turns a standard 44-card deck into a dungeon of monsters, weapons,
and potions:

- **Monsters:** Spades and clubs
- **Weapons:** Diamonds
- **Potions:** Hearts
- **Starting health:** 20
- **Room size:** Four cards
- **Cards resolved per room:** Three

Your goal is to survive the dungeon and finish with as much health as possible.
Your remaining health is your score.

## Features

- Fully offline play
- 44-card dungeon deck
- Barehanded and weapon-based combat
- Health and potion limits
- Room fleeing
- Opening-room protection
- Full-screen mode
- Responsive desktop and mobile interface
- No accounts, server, dependencies, or build process

## Play

Open [`index.html`](index.html) in a modern browser.

1. Reveal four cards to form a room.
2. Choose three cards to resolve.
3. Leave the fourth card to carry into the next room.
4. Defeat monsters, equip weapons, or use potions to survive.
5. Clear the dungeon while your health remains above zero.

Use **Full screen** to fill the browser window. Open **Settings** to view the
app version.

## Rules

[Official Scoundrel rules (PDF)](https://stfj.net/art/2011/Scoundrel.pdf)

### Deck

Remove the jokers, the red face cards, and the red aces from a standard deck,
then shuffle the remaining 44 cards:

| Card suit | Role | Value |
| --- | --- | --- |
| Spades and clubs | Monsters | 2–14 |
| Diamonds | Weapons | 2–10 |
| Hearts | Potions | 2–10 |

For monsters, number cards use their printed value; Jack = 11, Queen = 12,
King = 13, and Ace = 14.

### Rooms

- Reveal four cards to begin a room.
- Resolve three cards in any order.
- Carry the unresolved card into the next room, which receives three new cards.
- You may flee instead of resolving a room. Place all four cards on the bottom
  of the dungeon deck, reveal a new room, and shuffle no cards. You cannot flee
  from two rooms in a row.

When the dungeon deck is empty, continue resolving the remaining room cards
until none remain.

The opening room is protected: it always contains a weapon, or the total value
of its monsters is no more than 20.

### Combat

- **Barehanded:** Lose health equal to the monster's full value.
- **Weapon:** Lose `max(0, monster value - weapon value)` health.
- Equipping a weapon replaces the previous one.
- A weapon's first attack can target any monster.
- Afterward, it can only attack monsters at or below the value of the last
  monster it defeated.
- Monsters outside the weapon limit may still be fought barehanded.

### Potions

Potions restore health up to the 20-point maximum. Only one potion can heal you
per room; additional potions resolved in that same room are discarded without
healing.

### Winning and losing

- **Win:** Clear the dungeon while alive. Your remaining health is your score.
- **Lose:** If health reaches zero or less, the run ends. Your score is the
  negative total value of monsters still left in the dungeon and room.

## Roadmap

The current release is a self-contained offline prototype. Potential future
enhancements include:

- Native desktop packaging
- Additional dungeon themes and wallpapers
- Optional ambient music
- Expanded settings and accessibility options
