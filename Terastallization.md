Terastallization is a gimmick mechanic that allows one Pokemon on your team to change its typing for the rest of battle. Pokemon that terastallize into their own type will receive increased STAB.

## Tera Orbs
The following items are considered valid Dynamax Bands by Gimme That Gimmick.
- Any item in the `gimme-that-gimmick:tera_orbs` tag.
  - Which includes the built-in Tera Orb item.
  - Includes anything in the `gimme-that-gimmick:breakable_tera_orbs` tag.
- Any item with the `gimme-that-gimmick:tera_orb` item data component.
  - Which includes the built-in Tera Orb item.
- Any item enchanted with an enchantment that contains the `gimme-that-gimmick:tera_orb` enchantment component.
  - There is also a `gimme-that-gimmick:terastal` enchantment provided by GTG, which contains this component.

## Breakable Tera Orbs
Optionally, the Tera Orb can have durability and become unusable when out of durability. Battling with a Terapagos in your team or using a healing station will repair the Tera Orb.

This feature only applies to items in the `gimme-that-gimmick:breakable_tera_orbs` tag and does not apply to items enchanted with Terastal.

## Tera Type
A Pokemon's Tera Type can be changed to a new type by using 50 Tera Shards of that type on it. Using a Tera Orb on a Pokemon will display its current Tera Type.

## Activation
In order to use Terastallization, the user must _start_ the battle with a Tera Orb (or equivalent) equipped. During move-selection a Terastallization toggle button will appear.

Due to a GUI bug in Cobblemon, toggling Terastallization when Dynamax is also available will alter the move selection to show Max Moves instead. This bug is purely cosmetic, but to avoid confusion and since GTG is a fully serverside mod, Terastallization and Dynamax cannot be available to the same player at the same time. If a player is holding both a Tera Orb and a Dynamax Band at the same time, only Terastallization will be made available to the player.

You can only Terastallize one Pokemon per battle.

## Visual Effect
Terastallization has reserved identifiers for [EffectsData](https://github.com/Provismet/Gimme-That-Gimmick/wiki/EffectsData).

When a Pokemon Terastallizes, GTG will attempt to run the following effects in order, stopping when one is found.
- `gimme-that-gimmick:terastallization_<SPECIES + FORM SHOWDOWN ID>_<TERA TYPE>`
- `gimme-that-gimmick:terastallization_<SPECIES + FORM SHOWDOWN ID>`
- `gimme-that-gimmick:terastallization_<TERA TYPE>`
- `gimme-that-gimmick:terastallization`

For example, if a Hatterene (with Tera Fire) uses Terastallization, GTG will attempt to the following:
- `gimme-that-gimmick:terastallization_hatterene_fire`
- `gimme-that-gimmick:terastallization_hatterene`
- `gimme-that-gimmick:terastallization_fire`
- `gimme-that-gimmick:terastallization`
