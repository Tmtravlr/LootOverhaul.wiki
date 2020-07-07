# Loot Conditions - Can See Sky

## Structure:

| Property | Type | Description |
| --- | ---- | ----------- |
| direct | Boolean | If true, there can't be any blocks between this position and the sky. (Optional, defaults to false) |

## Description:

Will pass if this position can see the sky. If 'direct' is true, the position must see the sky directly. Otherwise, transparent blocks can be in between (like glass).

Example Usage: (only applies if there are no blocks between the loot position and the sky)
```json
"conditions": [
 	{
 		"condition": "lootoverhaul:can_see_sky",
 		"direct": true
 	}
]
```

| [Previous - Random Chance With Fortune](https://github.com/Tmtravlr/LootOverhaul/wiki/Loot%20Conditions%20-%20Random%20Chance%20With%20Fortune) | [Back](https://github.com/Tmtravlr/LootOverhaul/wiki/Home) | [Next - Silk Touch](https://github.com/Tmtravlr/LootOverhaul/wiki/Loot%20Conditions%20-%20Silk%20Touch) |
| --- |:----:| ---:|