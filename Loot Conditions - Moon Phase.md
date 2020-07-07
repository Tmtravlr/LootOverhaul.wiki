# Loot Conditions - Moon Phase

## Structure:

| Property | Type | Description |
| --- | ---- | ----------- |
| phase | String or String List | The moon phases. Valid options are NEW, WAXING_CRECENT, FIRST_QUARTER, WAXING_GIBBOUS, FULL, WANING_GIBBOUS, LAST_QUARTER, and WANING_CRECENT. |

## Description:

Will pass if the moon is in one of these phases.

Example Usage: During a full moon
```json
"conditions": [
 	{
 		"condition": "lootoverhaul:moon_phase",
 		"phase": "FULL"
 	}
]
```
Example Usage: During a crecent moon
```json
"conditions": [
 	{
 		"condition": "lootoverhaul:moon_phase",
 		"phase": [
 			"WAXING_CRECENT",
 			"WANING_CRECENT"
		]
 	}
]
```

| [Previous - Light Level](https://github.com/Tmtravlr/LootOverhaul/wiki/Loot%20Conditions%20-%20Light%20Level) | [Back](https://github.com/Tmtravlr/LootOverhaul/wiki/Home) | [Next - NBT Matches](https://github.com/Tmtravlr/LootOverhaul/wiki/Loot%20Conditions%20-%20NBT%20Matches) |
| --- |:----:| ---:|