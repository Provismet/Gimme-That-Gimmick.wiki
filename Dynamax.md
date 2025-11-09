Dynamax is a gimmick mechanic that allows one Pokemon on your team to become really big, gain increased max HP, and perform Max Moves. This effect lasts for 3 turns.

## Dynamax Bands
The following items are considered valid Dynamax Bands by Gimme That Gimmick.
- Any item in the `gimme-that-gimmick:dynamax_bands` tag.
  - Which includes the built-in Dynamax Band item.
- Any item with the `gimme-that-gimmick:dynamax_band` item data component.
  - Which includes the built-in Dynamax Band item.
- Any item enchanted with an enchantment that contains the `gimme-that-gimmick:dynamax_band` enchantment component.
  - There is also a `gimme-that-gimmick:dynamax` enchantment provided by GTG, which contains this component.

## Gigantamax
Some Pokemon can instead Gigantamax. This is an alternate version of Dynamax that also gives the Pokemon a new form. A Pokemon must have the Gigantax Factor in order to do this. Feeding a Pokemon with Max Soup will toggle their Gigantamax Factor.

Using a Dynamax Band on a Pokemon will display its Gigantamax Factor and Dynamax Level.

## Dynamax Level
The Dynamax Level determines how much increased max HP a Pokemon receives when Dynamaxing. This level goes up to 10 by default and is viewable in the summary tab. Feeding a Pokemon with Dynamax Candy will increase its Dynamax Level by 1.

## Activation
In order to use Dynamax, the user must _start_ the battle with a Dynamax Band (or equivalent) equipped and be standing close to a Power Spot block. During move-selection a Dynamax toggle button will appear, allowing the user to Dynamax and select a Max Move.

You can only Dynamax one Pokemon per battle.

## Visual Effect
Dynamax has reserved identifiers for [EffectsData](https://github.com/Provismet/Gimme-That-Gimmick/wiki/EffectsData).

When a Pokemon uses a Z-Move, GTG will attempt to run the following effects in order, stopping when one is found.
- `gimme-that-gimmick:dynamax_<SPECIES + FORM SHOWDOWN ID>`
- `gimme-that-gimmick:dynamax`

For example, if a Tsareena Dynamaxes, GTG will attempt to the following:
- `gimme-that-gimmick:dynamax_tsareena`
- `gimme-that-gimmick:dynamax`
