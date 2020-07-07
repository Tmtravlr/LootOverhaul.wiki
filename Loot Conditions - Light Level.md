# Loot Conditions - Light Level

## Structure:

| Property | Type | Description |
| --- | ---- | ----------- |
| level | Float or Float Range | The light level. |
| type | String or String List | The type of light to check. Valid options are SKY, BLOCK, and COMBINED. (Optional, defaults to COMBINED). |

## Description:

Checks the light level, either for the sky, blocks (like torches), or combined (highest of the two)

Example Usage: In high sunlight
```json
"conditions": [
 	{
 		"condition": "lootoverhaul:light_level",
 		"type": "SKY",
 		"level": {
 			"min": 10
 		}
 	}
]
```
Example Usage: In low torchlight
```json
"conditions": [
 	{
 		"condition": "lootoverhaul:light_level",
 		"type": "BLOCK",
 		"level": {
 			"max": 5
 		}
 	}
]
```
Example Usage: In pitch darkness
```json
"conditions": [
 	{
 		"condition": "lootoverhaul:light_level",
 		"type": "COMBINED",
 		"level": 0
 	}
]
```

| [Previous - Global Variable](https://github.com/Tmtravlr/LootOverhaul/wiki/Loot%20Conditions%20-%20Global%20Variable) | [Back](https://github.com/Tmtravlr/LootOverhaul/wiki/Home) | [Next - Moon Phase](https://github.com/Tmtravlr/LootOverhaul/wiki/Loot%20Conditions%20-%20Moon%20Phase) |
| --- |:----:| ---:|