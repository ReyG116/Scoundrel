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

These rules describe how to play the standalone card game and how this browser
build implements it. The official rules above are the authoritative reference;
the [Combat](#combat) section also notes a small ruleset difference in this
build.

### Deck and setup

Scoundrel uses 44 cards from a standard 52-card deck:

- Remove all four jokers.
- Remove the red aces.
- Remove the Jacks, Queens, and Kings of hearts and diamonds.
- Leave the 26 black monsters, 9 diamond weapons, and 9 heart potions.
- Shuffle the 44 remaining cards and place them facedown as the dungeon deck.
- Start with 20 health.

| Card suit | Role | Value |
| --- | --- | --- |
| Spades and clubs | Monsters | 2–14 |
| Diamonds | Weapons | 2–10 |
| Hearts | Potions | 2–10 |

For monsters, number cards use their printed value; Jack = 11, Queen = 12,
King = 13, and Ace = 14.

### Entering rooms

1. Reveal the top four cards of the dungeon deck to form a room.
2. Resolve three of the four cards, in any order.
3. Leave the fourth card in the room.
4. Add three new cards to the remaining card for the next room.

This means a room may contain four cards at the start, but the next room is
formed from the carried card plus three newly revealed cards. Continue this
pattern until the dungeon deck is empty.

If fewer than three cards remain when a room is resolved, face the remaining
cards until the room is empty. When the deck and room contain no cards, the
dungeon is cleared.

The opening room is protected so a new run is not immediately unwinnable:
it will contain a weapon, or the combined damage of its monsters will be no
greater than the starting 20 health.

### Fleeing

Instead of resolving a room, you may flee when all four cards are still in the
room:

- Return all four cards to the bottom of the dungeon deck without shuffling
  them.
- Reveal a completely new room of four cards.
- Reset the potion limit for the new room.
- You cannot flee from two rooms in a row.

Fleeing is a tactical retreat, not a way to remove cards permanently. The cards
you leave behind remain in the dungeon and may appear again.

### Combat

Black cards are monsters. Spades and clubs have values from 2 to 14:

- **Fight barehanded:** Defeat the monster and lose health equal to its full
  value.
- **Use a weapon:** Defeat the monster and lose
  `max(0, monster value - weapon value)` health.

Red diamonds are weapons. Equipping a diamond card replaces the currently
equipped weapon; the old weapon is discarded. Diamond values range from 2 to 10.

When a weapon is new or has not defeated a monster yet, its next attack may
target any monster. After each successful weapon attack, the weapon's next
monster must be equal to or lower than the last monster defeated.

**Browser-build variant:** This implementation uses an inclusive limit:
`monster value <= last monster value`. The official rules use the same general
descending-weapon idea but describe a stricter limit after a monster is defeated.
If a monster is outside your weapon's allowed range, you may still fight it
barehanded.

### Potions

Hearts are potions with values from 2 to 10. Resolving a potion restores health
by its value, up to the maximum of 20. Healing cannot push health above 20.

You may benefit from only one potion per room. The first potion encountered and
resolved in that room may heal you. Any additional potion resolved in the same
room is discarded without restoring health. The potion limit resets when the
room advances or after fleeing.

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
