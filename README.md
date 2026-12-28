# Scoundrel

> **Personal project:** Built in spare time with AI-assisted development.
> Updates and maintenance may be irregular.

An offline browser version of the solo dungeon-crawl card game **Scoundrel**.
It runs directly from `index.html` with no account, server, build step,
dependencies, or internet connection.

![Scoundrel gameplay preview](assets/scroundle-preview.png)

## Overview

Build a 44-card dungeon from a standard deck, then survive its monsters while
using weapons and potions.

- Start with 20 health.
- Face four cards in each room.
- Resolve three cards and carry one into the next room.
- Each run ends by clearing the dungeon or reaching zero health.
- Remaining health is the winning score.

## Play

Open [`index.html`](index.html) in a modern browser, then:

1. Choose a card in the room.
2. Fight monsters barehanded or with an eligible weapon.
3. Equip diamonds or use hearts to restore health.
4. Resolve three cards to advance to the next room.
5. Repeat until the dungeon is cleared or your health reaches zero.

Use **Full screen** to fill the browser window. Open **Settings** to view the
app version, or start again after a run ends.

## Rules

[Official Scoundrel rules (PDF)](https://stfj.net/art/2011/Scoundrel.pdf)

### Deck

Remove the jokers, red aces, and red Jacks, Queens, and Kings from a standard
deck. Shuffle the remaining 44 cards:

| Suit | Card type | Value |
| --- | --- | --- |
| Spades and clubs | Monsters | 2–14 |
| Diamonds | Weapons | 2–10 |
| Hearts | Potions | 2–10 |

For monsters, Jack = 11, Queen = 12, King = 13, and Ace = 14. Number cards use
their printed values.

### Rooms

Reveal four cards to make a room. Resolve three cards in any order, then carry
the unresolved card into the next room, where three more cards are added.

Continue until the dungeon deck is empty. Resolve the remaining cards in the
final room to clear the dungeon. The opening room is protected: it either
contains a weapon or has no more than 20 combined monster damage.

### Fleeing

You may flee before resolving any card in a four-card room:

- Put all four cards at the bottom of the dungeon deck.
- Reveal a new room of four cards.
- Reset the potion limit for the new room.
- Do not flee from two rooms in a row.

### Monsters

Spades and clubs are monsters. Resolve a monster by choosing one of two combat
methods:

- **Barehanded:** Lose health equal to the monster's value.
- **With a weapon:** Lose `max(0, monster value - weapon value)` health.

If health reaches zero or less, the run ends immediately.

### Weapons

Diamonds are weapons. Equipping a weapon replaces the previous weapon.

A newly equipped weapon can attack any monster. After an attack, the weapon may
only be used against monsters with a value at or below the last monster it
defeated. The browser build applies this limit inclusively:
`monster value <= last monster value`.

A monster outside that limit can still be defeated barehanded.

### Potions

Hearts are potions. Resolving a potion restores up to its value, without
raising health above 20.

Only the first potion resolved in a room provides healing. Additional potions
resolved in the same room are discarded. The potion limit resets after the room
advances or after fleeing.

### Winning and losing

- **Win:** Clear the dungeon while alive. Your remaining health is the score.
- **Lose:** Run out of health. Your score is negative and equals the combined
  value of the monsters still in the dungeon deck or current room.

## Roadmap

Potential future enhancements include native desktop packaging, additional
dungeon themes and wallpapers, and optional ambient music.
