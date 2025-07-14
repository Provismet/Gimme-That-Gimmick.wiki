A registered object that describes a special effect to play around a Pokemon. Effects can be attached to form changes.

Certain EffectsData ids are reserved for certain battle events and will be played if they are found. The list of effects for each event can be found on that event's wiki page.

## File Location
`data/<namespace>/gimme-that-gimmick/effects/<path>.json`

## Field
| Field | Type | Default | Description |
| :---- | :--- | :------ | :---------- |
| `particles` | [ParticleAnimation](https://github.com/Provismet/Gimme-That-Gimmick/wiki/ParticleAnimation) | _Optional_ | Describes the particle effect to play. |
| `formDelaySeconds` | Float | `0.0` | The number of seconds to wait until changing the Pokemon's form (battle only, will be instant out-of-battle). |
| `animation` | String | _Optional_ | The name of the animation to play, occurs after `formDelaySeconds` has elapsed. Occurs instantly out-of-battle. |
| `sound` | SoundEvent | _Optional_ | The sound event to play. |

## Examples
Simple example of an effect that will play automatically when a Pokemon mega evolves.  
`data/gimme-that-gimmick/gimme-that-gimmick/effects/mega_evolution.json`
```json
{
    "animation": "cry",
    "formDelaySeconds": 2.5,
    "particles": {
        "type": "vanilla",
        "layers": [
            {
                "count": 3,
                "id": "minecraft:heart",
                "maxDistance": 1.0
            },
            {
                "count": 50,
                "id": "minecraft:crit",
                "maxDistance": 3.0
            }
        ]
    },
    "sound": {
        "sound_id": "minecraft:item.totem.use"
    }
}
```

Example of a particle effect using Cobblemon's Snowstorm system.  
`data/<namespace>/gimme-that-gimmick/effects/<path>.json`
```json
{
    "animation": "cry",
    "formDelaySeconds": 2.0,
    "particles": {
        "type": "snowstorm",
        "particleId": "cobblemon:example_snowstorm",
        "sourceLocators": [
            "target"
        ]
    },
    "sound": {
        "sound_id": "minecraft:block.amethyst_block.chime"
    }
}
```
