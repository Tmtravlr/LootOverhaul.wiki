# Loot Conditions - Tool Type

## Structure:

| Property | Type | Description |
| --- | ---- | ----------- |
| type | String or String List | The tool types to check for. Known values are pickaxe, axe, shovel, hoe, sword, shears, and bow. It's possible for mods to add new ones. |

## Description:

Changes the drops based on tool type killed or harvested with.

Example Usage: Single type
```json
"conditions": [
 	{
 		"condition": "lootoverhaul:tool_type",
 		"type": "shears"
 	}
]
```
Example Usage: Array
```json
"conditions": [
 	{
 		"condition": "lootoverhaul:tool_type",
 		"type": [
 			"pickaxe",
 			"axe"
 		]
 	}
]
```

| [Previous - Silk Touch](https://github.com/Tmtravlr/LootOverhaul/wiki/Loot%20Conditions%20-%20Silk%20Touch) | [Back](https://github.com/Tmtravlr/LootOverhaul/wiki/Home) | [Next - Weather](https://github.com/Tmtravlr/LootOverhaul/wiki/Loot%20Conditions%20-%20Weather) |
| --- |:----:| ---:|