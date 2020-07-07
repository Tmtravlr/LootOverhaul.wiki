# Loot Conditions - Or

## Structure:

| Property | Type | Description |
| --- | ---- | ----------- |
| conditions | Condition Object List | The conditions to check; at least one must pass. |

## Description:

Will pass of any of its conditions pass

Example Usage: (will pass if in a 'watery' biome or it's raining/storming)
```json
"conditions": [
 	{
 		"condition": "lootoverhaul:or",
 		"conditions": [
 			{
 				"condition": "lootoverhaul:in_biome_type",
 				"biome_types": [
 					"WATER"
 				]
 			},
 			{
 				"condition": "lootoverhaul:weather",
 				"weather": [
 					"RAIN",
 					"THUNDER"
 				]
 			}
 		]
 	}
]
```

| [Previous - And](https://github.com/Tmtravlr/LootOverhaul/wiki/Loot%20Conditions%20-%20And) | [Back](https://github.com/Tmtravlr/LootOverhaul/wiki/Home) | [Next - Random Chance With Fortune](https://github.com/Tmtravlr/LootOverhaul/wiki/Loot%20Conditions%20-%20Random%20Chance%20With%20Fortune) |
| --- |:----:| ---:|