Describes how to handle a Pokemon's in-battle form changes.

## File Location
`data/<namespace>/gimme-that-gimmick/battle_form/<path>.json`

## Fields
| Field | Type | Default | Description |
| :---- | :--- | :------ | :---------- |
| `default` | PokemonTransformation | | The default form of the Pokemon that will be used when resetting the form, or if the Pokemon attempts to change into a form not listed. |
| `forms` | Map of String-PokemonTransformation pairs | | A map of the Pokemon's alternate forms. Contains a mapping of form name to PokemonTransformation. |

> [!NOTE]
> The name of the form is provided by Cobblemon's form change event. It may not always be easily predictable without manual inspectation.

### Pokemon Transformation
This is a special object used only by BattleForm objects. It combines [PokemonFeatures](https://github.com/Provismet/Gimme-That-Gimmick/wiki/PokemonFeatures) with [EffectsData](https://github.com/Provismet/Gimme-That-Gimmick/wiki/EffectsData).

| Field | Type | Default | Description |
| :---- | :--- | :------ | :---------- |
| `features` | [PokemonFeatures](https://github.com/Provismet/Gimme-That-Gimmick/wiki/PokemonFeatures) | | The features to apply for this form. |
| `effect` | Identifier | _Optional_ | The id of the [EffectsData](https://github.com/Provismet/Gimme-That-Gimmick/wiki/EffectsData) to apply for this form change. |

## Examples
Transformations for most _vanilla_ Pokemon are included in Gimme That Gimmick's internal datapack, some more complex cases such as Zygarde are instead hardcoded. They can be viewed [here](https://github.com/Provismet/Gimme-That-Gimmick/tree/master/src/main/generated/data/cobblemon/gimme-that-gimmick/battle_form).

Notable examples:  
`data/cobblemon/gimme-that-gimmick/battle_form/aegislash.json`
```json
{
    "default": {
        "features": {
            "stance_forme": "shield"
        }
    },
    "forms": {
        "blade": {
            "features": {
                "stance_forme": "blade"
            }
        }
    }
}
```

`data/cobblemon/gimme-that-gimmick/battle_form/castform.json`
```json
{
    "default": {
        "features": {
            "forecast_form": "normal"
        }
    },
    "forms": {
        "rainy": {
            "features": {
                "forecast_form": "rainy"
            }
        },
        "snowy": {
            "features": {
                "forecast_form": "snowy"
            }
        },
        "sunny": {
            "features": {
                "forecast_form": "sunny"
            }
        }
    }
}
```