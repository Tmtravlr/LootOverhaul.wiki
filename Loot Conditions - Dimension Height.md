# Loot Conditions - Dimension Height

## Structure:

| Property | Type | Description |
| --- | ---- | ----------- |
| height | Float or Float Range | The height of the dimension. |

## Description:

Will pass if the current dimension's 'actual' height is in this height range.

Example Usage: (looks for 'shorter' dimensions like the Nether, which is 128 blocks tall)
```json
"conditions": [
 	{
 		"condition": "lootoverhaul:dimension_height"
 		"height": {
 			"min": 64
 			"max": 128
 		}
 	}
]
```

| [Previous - Dimension Has Sky](https://github.com/Tmtravlr/LootOverhaul/wiki/Loot%20Conditions%20-%20Dimension%20Has%20Sky) | [Back](https://github.com/Tmtravlr/LootOverhaul/wiki/Home) | [Next - Dimension Water Vaporizes](https://github.com/Tmtravlr/LootOverhaul/wiki/Loot%20Conditions%20-%20Dimension%20Water%20Vaporizes) |
| --- |:----:| ---:|