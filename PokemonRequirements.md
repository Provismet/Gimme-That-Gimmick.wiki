Describes a predicate against a Pokemon. Each field is a condition that the Pokemon must fulfil for the predicate to pass.

## Fields
| Field | Type | Default | Description |
| :---- | :--- | :------ | :---------- |
| `speciesShowdownIds` | List of Strings | _Optional_ | If present, the Pokemon's species _Showdown id_ must be be in this list. |
| `formShowdownIds` | List of Strings | _Optional_ | If present, the Pokemon's form _Showdown id_ must be be in this list. |
| `requiredAspects` | List of Strings | _Optional_ | If present, the Pokemon must contain all aspects in this list. |
| `blacklistedAspects` | List of Strings | _Optional_ | If present, the Pokemon cannot contain any of the aspects in this list. |
| `requiredMoves` | List of Strings | _Optional_ | If present, the Pokemon must have all moves (showdown IDs) listed. |
| `blacklistedMoves` | List of Strings | _Optional_ | If present, the Pokemon cannot have moves matching any of the showdown IDs listed. |

> [!NOTE]
> Showdown ids are defined as the name of the Pokemon or form, all lowercase letters with no numbers or special characters. This is commonly just the name of the species file.

## Examples
Accept any Pokemon with the `alolan` aspect:
```json
"requirements": {
    "requiredAspects": ["alolan"]
}
```

Accept only the standard (Kanto) form of Meowth:
```json
"requirements": {
    "speciesShowdownIds": ["meowth"],
    "formShowdownIds": ["normal"]
}
```

Accept any regional variant:
```json
"requirements": {
    "formShowdownIds": [
        "alola",
        "galar",
        "hisui"
    ]
}
```