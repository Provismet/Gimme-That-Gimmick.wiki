## Where should I ask questions?
In the [discussion forum](https://github.com/Provismet/Gimme-That-Gimmick/discussions/categories/questions). Historically I have also responded to Discord DMs, but the discussion forum is better for my sanity and may already have the question you want to ask. :)

## Why won't the textures work?
If every item appears as a vanilla item to you (such as an Iron Ingot) it means that you do not have the resource pack downloaded.

This could point to an incorrect Polymer configuration on the server. The server admin should use Polymer to generate the resource pack and then distribute that to players.  
If the server already has an existing resource pack, then I recommend using Polymer's built-in features to automatically merge that pack into the generated Polymer resource pack.

Read the [Polymer Wiki](https://polymer.pb4.eu/latest/) for more information.

## Can I make custom Mega Pokemon?
Yes, this requires the following:
- Showdown code for the Mega Stone.
- The Cobblemon datapack file for adding the Mega form.
  - You don't have to override the entire species file, you can create a new file under `species_additions` for this.
- The Gimme That Gimmick datapack file to add the new Mega Stone in-game.
  - Check the [wiki page](https://github.com/Provismet/Gimme-That-Gimmick/wiki/MegaStone) for detailed instructions.

You do not need to be a developer to create a Mega Stone, the process is rather simple.

This is the Showdown code for Abomasite. To create your own Mega Stone simply edit this insert to use the name of the new Pokemon's species instead. The `num` field is a numerical ID and must be unique. Feel free to change this value to a much higher number; if it doesn't work, check the logs for errors and try again.
```javascript
abomasite: {
    name: "Abomasite",
    spritenum: 575,
    megaStone: "Abomasnow-Mega",
    megaEvolves: "Abomasnow",
    itemUser: ["Abomasnow"],
    onTakeItem(item, source) {
      if (item.megaEvolves === source.baseSpecies.baseSpecies)
        return false;
      return true;
    },
    num: 674,
    gen: 6,
    isNonstandard: "Past"
}
```

## How do I get certain items?
It's up to you to create the answer to that question.

Gimme That Gimmick adds new items and blocks but intentionally does not provide any method of obtaining those items. Servers must create their own methods for players to obtain the items. For example: putting Mega Stones in random loot from structures or creating a world gen feature to let patches of Max Mushrooms grow in the world.

## Are the new Megas from Legends Z-A included?
No, but you can add them yourself with a datapack. Look at the section for custom Megas for an explanation on how to do this.

I've chosen not to include the new Megas from Legends Z-A for a few reasons.
- They do not have abilities.
  - Until Pokemon Champions releases, these Pokemon do not have known abilities. Their stats may also be subject to change.
- Not every server will want them.
- At the time of writing new ones are still being released.
- All existing Megas are actually built-in with Cobblemon. GTG only provides the mechanic to perform Mega Evolution, it doesn't actually include the Megas themselves as you already have that data.

## Shameless plug?
You should also try my free serverside breeding mod, [Daycare+](https://modrinth.com/mod/daycareplus). It's (probably) the most customisable and extensive breeding implementation available right now, with a large config and data-driven functionality. It was designed from the ground up to avoid the awful AFK issues caused by other- \*gets pulled off-stage and beaten\*