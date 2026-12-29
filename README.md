# Pokémon e-Reader Collection

A Game Boy Advance ROM hack that puts the playable Pokémon-e card programs on one cartridge, with no e-Reader or cards needed.
It starts straight in a menu, sorted by type, with a preview picture for every entry.

| Main menu | Mini-games | Diving Corsola |
|:---:|:---:|:---:|
| ![Main menu](images/01-menu.png) | ![Mini-games list](images/02-mini-games.png) | ![Diving Corsola](images/03-diving-corsola.png) |
| **Dancing Pikachu** | **Construction Action** | **Construction Escape** |
| ![Dancing Pikachu](images/04-dancing-pikachu.png) | ![Construction Action level](images/05-construction-action.png) | ![Construction Escape board](images/06-construction-escape.png) |
| **Melody Box** | **Pokédex list** | **Pokédex page** |
| ![Melody Box](images/07-melody-box.png) | ![Aquapolis card list](images/08-pokedex-list.png) | ![Bulbasaur in the Pokédex viewer](images/09-pokedex-entry.png) |

## What is inside

| Category | Entries |
|---|---|
| Mini-Games (US) | 22 |
| Japanese Mini-Games | 4 |
| Interactive Pokémon | 3 |
| Cartoons | 10 |
| Construction Action levels, six screens each | 9 |
| Action Players | 9 |
| Construction Escape parts | 20 |
| Melody Box music, sounds and patterns | 81 |
| Tools and Events | 5 |
| Pokédex pages from US cards, by card set | 569 |

Battle cards (attacks and Poké-Powers), Trainer and Energy card text, and the Japanese Pokédex strips are not included.

## How to play

You need your own copy of the American e-Reader ROM, **e-Reader (USA)**. No ROM is included here, so please don't ask for one.

| | Original e-Reader (USA) | Patched |
|---|---|---|
| Size | 8,388,608 bytes | 16,777,216 bytes |
| CRC32 | `8B27CD67` | `65A63FCC` |
| SHA-1 | `4b7005e81ee9ffee333b3f6095c3611800b56588` | `9c1b9781aa422911dea28a9ec82830a64b1270df` |

1. Download the `.bps` file from the [latest release](../../releases/latest).
2. Open a BPS patcher, such as [Rom Patcher JS](https://www.marcrobledo.com/RomPatcher.js/) in your browser or Floating IPS.
3. Choose your e-Reader (USA) ROM and the patch, then apply it.
4. Play the new ROM in a GBA emulator, or on a flashcart that takes 16 MB games (not tested).

With Python 3 you can use the included script instead:

    python3 apply_bps.py "e-Reader (USA).gba" patch/pokemon-e-reader-collection-v2.0.bps "Pokemon e-Reader Collection.gba"

## Controls

- **A** opens, **B** goes back, **L/R** jump a page.
- **SELECT** adds a part to the Construction Escape board, Action level or Melody Box song you already have, instead of starting a new one.
- **SCAN CARD** in those three programs returns to the collection's list so you can pick another part.
- In Construction Action, **Down + A** is the high jump.
- In the Pokédex, **A** shows evolutions and **Left/Right** switch pages.

## Known issues

- Tested in the mGBA emulator only, not on real hardware.
- The Construction Action levels have not been played through to the end.
- Rally Password restarts the console when you leave it. The original program does this too.
- Many Melody Box and Construction names were chosen for this menu and are not official titles.

## Credits

- **fursoftware:** project
- **Claude (Anthropic):** programming and testing
- **mGBA**, used for testing

This is an unofficial, non-commercial fan project. It is not affiliated with or endorsed by Nintendo, Creatures, GAME FREAK, HAL Laboratory or The Pokémon Company.
Pokémon, the e-Reader and the card programs belong to their respective owners.
