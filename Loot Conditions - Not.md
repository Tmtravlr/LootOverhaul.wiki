# Loot Conditions - Not

## Structure:

| Property | Type | Description |
| --- | ---- | ----------- |
| conditions | Condition Object List | List of conditions to negate. |

## Description:

Will pass if all its conditions are false

Example Usage: (only applies if not in a deep ocean biome)
```json
"conditions": [
 	{
 		"condition": "lootoverhaul:not",
 		"conditions": [
 			{
 				"condition": "lootoverhaul:in_biome",
 				"biomes": [
 					"minecraft:deep_ocean"
 				]
 			}
 		]
 	}
]
```

| [Previous - Near Block](https://github.com/Tmtravlr/LootOverhaul/wiki/Loot%20Conditions%20-%20Near%20Block) | [Back](https://github.com/Tmtravlr/LootOverhaul/wiki/Home) | [Next - And](https://github.com/Tmtravlr/LootOverhaul/wiki/Loot%20Conditions%20-%20And) |
| --- |:----:| ---:|