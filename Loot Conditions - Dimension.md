# Loot Conditions - Dimension

## Structure:

| Property | Type | Description |
| --- | ---- | ----------- |
| dimension | String or String List | The dimension names. (Optional, must have this or dimension_id) |
| dimension_id | Integer or Integer List | The dimension number ids. (Optional, must have this or dimension) |

## Description:

Will pass if inside one of these dimensions.

Example Usage:
```json
"conditions": [
 	{
 		"condition": "lootoverhaul:dimension",
 		"dimension": [
 			"overworld",
 			"the_end"
 		]
 	}
]
```
Or:
```json
"conditions": [
 	{
 		"condition": "lootoverhaul:dimension",
 		"dimension": "the_nether"
 	}
]
```
And it is also compatible with dimension ids:
```json
"conditions": [
 	{
 		"condition": "lootoverhaul:dimension",
 		"dimension_id": [
 			0,
 			1
 		]
 	}
]
```
Or:
```json
"conditions": [
 	{
 		"condition": "lootoverhaul:dimension",
 		"dimension_id": -1
 	}
]
```

| [Previous - Difficulty](https://github.com/Tmtravlr/LootOverhaul/wiki/Loot%20Conditions%20-%20Difficulty) | [Back](https://github.com/Tmtravlr/LootOverhaul/wiki/Home) | [Next - Dimension Has Sky](https://github.com/Tmtravlr/LootOverhaul/wiki/Loot%20Conditions%20-%20Dimension%20Has%20Sky) |
| --- |:----:| ---:|