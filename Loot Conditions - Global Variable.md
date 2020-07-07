# Loot Conditions - Global Variable

## Structure:

| Property | Type | Description |
| --- | ---- | ----------- |
| name | String | The name of the variable. |
| type | String | The type of the variable. Valid options are string, integer, float, and boolean. (Optional, must be set for value to work) |
| value | Basically anything | The values the variable can be. If not set, just checks if the variable exists. (Optional) |

## Description:

Will pass if the stored global variable is one of these values. Could be 
a single value, a list, or a min/max range.

Example Usage:
```json
"conditions": [
 	{
 		"condition": "lootoverhaul:global_variable",
 		"name": "some_variable",
 		"type": "string",
 		"value": [
 			"First Possible Value",
 			"Another Possible Value"
 		]
 	}
]
```
Or:
```json
"conditions": [
 	{
 		"condition": "lootoverhaul:global_variable",
 		"name": "times_looted",
 		"type": "integer",
 		"value": 4
 	}
]
```
Or:
```json
"conditions": [
 	{
 		"condition": "lootoverhaul:global_variable",
 		"name": "zombies_killed",
 		"type": "integer",
 		"value": {
 			"min": 6,
 			"max": 12
 		}
 	}
]
```
Or:
```json
"conditions": [
 	{
 		"condition": "lootoverhaul:global_variable",
 		"name": "player_has_killed_wither",
 		"type": "boolean",
 		"value": true
 	}
]
```
Or: Check if it exists
```json
"conditions": [
 	{
 		"condition": "lootoverhaul:global_variable",
 		"name": "player_has_killed_wither"
 	}
]
```

| [Previous - Entity Variable](https://github.com/Tmtravlr/LootOverhaul/wiki/Loot%20Conditions%20-%20Entity%20Variable) | [Back](https://github.com/Tmtravlr/LootOverhaul/wiki/Home) | [Next - Light Level](https://github.com/Tmtravlr/LootOverhaul/wiki/Loot%20Conditions%20-%20Light%20Level) |
| --- |:----:| ---:|