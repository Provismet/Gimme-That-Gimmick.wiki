Mega Evolution is a gimmick mechanic that allows one Pokemon on your team to enter its mega form once per battle.

## Mega Bracelets
The player must be holding a mega braclet (or have it equipped as armour) before the start of battle.  
The following items are considered valid Mega Bracelets by Gimme That Gimmick.
- Any item in the `gimme-that-gimmick:key_stones` tag.
  - Which includes the built-in mega bracelet item.
- Any item with the `gimme-that-gimmick:key_stone` item data component.
  - Which includes the built-in mega bracelet item.
- Any item enchanted with an enchantment that contains the `gimme-that-gimmick:key_stone` enchantment component.
  - There is also a `gimme-that-gimmick:key_stone` enchantment provided by GTG, which contains this component.

## Mega Stones
Gimme That Gimmick includes all vanilla mega stones in the creative menu. Custom mega stones can be made via addons, Filament, or through [datapack functionality](https://github.com/Provismet/Gimme-That-Gimmick/wiki/MegaStone).

## Activatation
### In-Battle
In order to mega evolve, the user must _start_ the battle with a mega bracelet (or equivalent) equipped. The Pokemon to mega evolve must be equipped with the correct mega stone.

When selecting a move, the user presses the mega button first. The Pokemon will then mega evolve on that turn and perform its move.

### Out of Battle
Using an item in the `gimme-that-gimmick:key_stones` tag on a Pokemon will allow it to mega evolve out of battle if it is holding the correct stone. A player may only have one Pokemon mega evolved out of battle at any given time.

The Pokemon will revert to its default state when a battle begins.

## Visual Effect
Mega Evolution has reserved identifiers for [EffectsData](https://github.com/Provismet/Gimme-That-Gimmick/wiki/EffectsData).

### In-Battle
When a Pokemon mega evolves, GTG will attempt to run the following effects in order, stopping when one is found.
- `gimme-that-gimmick:mega_evolution_<SPECIES + FORM SHOWDOWN ID>`
- `gimme-that-gimmick:mega_evolution`

For example, if a Mawile mega evolves, GTG will attempt to play the effect with id `gimme-that-gimmick:mega_evolution_mawile`. If this effect doesn't exist, then it will attempt to play `gimme-that-gimmick:mega_evolution`.

### Outside Battle
Effects work slightly differently outside of battle, so when mega evolving out of the battle the following effects are attempting instead.
- `gimme-that-gimmick:mega_evolution_outside_<SPECIES + FORM SHOWDOWN ID>`
- `gimme-that-gimmick:mega_evolution_outside`

For example, if Alolan Ninetales has a custom mega on your server and you try to mega evolve it out of battle, the mod will attempt `gimme-that-gimmick:mega_evolution_outside_ninetalesalola` and then `gimme-that-gimmick:mega_evolution_outside`.