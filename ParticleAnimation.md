An object that describes any form of particle effect. ParticleAnimation can be either vanilla particles or Cobblemon's Snowstorm particles.

# Vanilla Particles
## Fields
| Field | Type | Default | Description |
| :---- | :--- | :------ | :---------- |
| `type` | String | | Must be `"vanilla"` |
| `layers` | List of VanillaParticleLayer | | A list of particle types to spawn around the Pokemon. |

VanillaParticleLayer accepts the following fields.
| Field | Type | Default | Description |
| :---- | :--- | :------ | :---------- |
| `id` | Identifier | | The id of the particle to spawn. |
| `count` | Integer | | The number of particles to spawn. |
| `maxDistance` | Float | | The maximum distance to spawn particles from the Pokemon. Particles can be anywhere within this distance. |

## Examples
```json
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
}
```

# Snowstorm Particles
Snowstorm particle effects can be defined in resource packs. The [Cobblemon wiki](https://wiki.cobblemon.com/index.php/Tutorials/Creating_A_Particle_Effect) has more information.

## Fields
| Field | Type | Default | Description |
| :---- | :--- | :------ | :---------- |
| `type` | String | | Must be `"snowstorm"` |
| `id` | Identifier | | The id of the particle to spawn. |
| `sourceLocators` | List of Strings | `["root"]` | The locators to use for the Pokemon emitting the particle. |
| `targetLocators` | List of Strings | _Optional_ | The locators to use for the target, only applies when in battle. |

## Examples
```json
"particles": {
    "type": "snowstorm",
    "particleId": "cobblemon:example_snowstorm",
    "sourceLocators": [
        "target"
    ]
}
```