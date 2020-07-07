# Loot Conditions - And

## Structure:

| Property | Type | Description |
| --- | ---- | ----------- |
| conditions | Condition Object List | The conditions to check; all must pass. |

## Description:

Will pass of all if its conditions pass

Example Usage: (will pass if in a 'sandy' biome and it's clear out)
```json
"conditions": [
 	{
 		"condition": "lootoverhaul:and",
 		"conditions": [
 			{
 				"condition": "lootoverhaul:in_biome_type",
 				"biome_types": [
 					"SANDY"
 				]
 			},
 			{
 				"condition": "lootoverhaul:weather",
 				"weather": "CLEAR"
 			}
 		]
 	}
]
```

| [Previous - Not](https://github.com/Tmtravlr/LootOverhaul/wiki/Loot%20Conditions%20-%20Not) | [Back](https://github.com/Tmtravlr/LootOverhaul/wiki/Home) | [Next - Or](https://github.com/Tmtravlr/LootOverhaul/wiki/Loot%20Conditions%20-%20Or) |
| --- |:----:| ---:|