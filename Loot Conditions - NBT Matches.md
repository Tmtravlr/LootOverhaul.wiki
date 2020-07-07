# Loot Conditions - NBT Matches

## Structure:

| Property | Type | Description |
| --- | ---- | ----------- |
| tag | String | The tag to match. |
| target | String | The entity to match with. Valid options are THIS, KILLER, KILLER_PLAYER, LOOTER, LOOTER_PLAYER. (Optional, defaults to THIS) |

## Description:

Checks if an entity's nbt matches this tag.

Example Usage:
```json
"conditions": [
 	{
 		"condition": "lootoverhaul:nbt_matches",
 		"target": "this",
 		"tag": "{CustomName:\"Mr. Sir\"}"
 	}
]
```

| [Previous - Moon Phase](https://github.com/Tmtravlr/LootOverhaul/wiki/Loot%20Conditions%20-%20Moon%20Phase) | [Back](https://github.com/Tmtravlr/LootOverhaul/wiki/Home) | [Next - Near Block](https://github.com/Tmtravlr/LootOverhaul/wiki/Loot%20Conditions%20-%20Near%20Block) |
| --- |:----:| ---:|