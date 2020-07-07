# Loot Functions - Fortune Enchant

## Structure:

| Property | Type | Description |
| --- | ---- | ----------- |
| count | Integer or Integer Range | The number to increase per fortune level. |
| limit | Integer | The limit of how many can drop. (Optional) |

## Description:

Increases the drops based on the fortune enchantment level. Mirrors vanilla looting.

Example Usage:

Will drop 0-1 more every fortune level.
```json
"functions": [
 	{
 		"function": "lootoverhaul:fortune_enchant",
 		"count": {
			"min": 0,
			"max": 1
		},
 	}
]
```

| [Previous - Replace NBT](https://github.com/Tmtravlr/LootOverhaul/wiki/Loot%20Functions%20-%20Replace%20NBT) | [Back](https://github.com/Tmtravlr/LootOverhaul/wiki/Home) | [Next - Delay](https://github.com/Tmtravlr/LootOverhaul/wiki/Loot%20Functions%20-%20Delay) |
| --- |:----:| ---:|