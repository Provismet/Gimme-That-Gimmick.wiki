Z-Moves are a gimmick mechanic that allows one Pokemon on your team to perform a far more powerful version of an existing move.

## Z-Rings
The following items are considered valid Z-Rings by Gimme That Gimmick.
- Any item in the `gimme-that-gimmick:z-rings` tag.
  - Which includes the built-in Z-Ring item.
- Any item with the `gimme-that-gimmick:z_ring` item data component.
  - Which includes the built-in Z-Ring item.
- Any item enchanted with an enchantment that contains the `gimme-that-gimmick:z_ring` enchantment component.
  - There is also a `gimme-that-gimmick:z-power` enchantment provided by GTG, which contains this component.

## Z-Crystals
Gimme That Gimmick includes all vanilla Z-Crystals in the creative menu. Z-Crystals only require a Showdown mapping to function and can be made via addons or [datapack functionality](https://github.com/Provismet/Gimme-That-Gimmick/wiki/HeldItem).

## Activatation
In order to use a Z-Move, the user must _start_ the battle with a Z-Ring (or equivalent) equipped. After pressing the toggle in the move selection screen, you can select a Z-Move based on the type of Z-Crystal held by the Pokemon and the moves in its moveset.

You can only use one Z-Move per battle.

## Visual Effect
Z-Moves have reserved identifiers for [EffectsData](https://github.com/Provismet/Gimme-That-Gimmick/wiki/EffectsData).

### In-Battle
When a Pokemon uses a Z-Move, GTG will attempt to run the following effects in order, stopping when one is found.
- `gimme-that-gimmick:z_move_<SPECIES + FORM SHOWDOWN ID>_<TYPE>`
- `gimme-that-gimmick:z_move_<SPECIES + FORM SHOWDOWN ID>`
- `gimme-that-gimmick:z_move_<TYPE>`
- `gimme-that-gimmick:z_move`

For example, if a Mimikyu uses a ghost-type Z-Move, GTG will attempt to the following:
- `gimme-that-gimmick:z_move_mimikyu_ghost`
- `gimme-that-gimmick:z_move_mimikyu`
- `gimme-that-gimmick:z_move_ghost`
- `gimme-that-gimmick:z_move`
