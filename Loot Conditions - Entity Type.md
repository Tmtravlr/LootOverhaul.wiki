# Loot Conditions - Entity Type

## Structure:

| Property | Type | Description |
| --- | ---- | ----------- |
| type | String or String List | Entity ids the looted entity can be. (Optional, must have this or category) |
| category | String or String List | Some convenient categories this entity can be. Valid choices are MONSTER, ANIMAL, AMBIENT, NPC, GOLEM, UNDEAD, ARTHROPOD, ILLAGER (Optional, must have this or type) |

## Description:

Will pass if the entity killed/looted/etc. has this type or category.

Example Usage:
```json
"conditions": [
 	{
 		"condition": "lootoverhaul:entity_type",
 		"type": [
 			"minecraft:zombie",
 			"minecraft:skeleton"
 		]
 	}
]
```
Or with only one name:
```json
"conditions": [
 	{
 		"condition": "lootoverhaul:entity_type",
 		"type": "minecraft:chest_minecart"
 	}
]
```
Or with a category:
```json
"conditions": [
 	{
 		"condition": "lootoverhaul:entity_type",
 		"category": "ANIMAL"
 	}
]
```
Or with several categories:
```json
"conditions": [
 	{
 		"condition": "lootoverhaul:entity_type",
 		"category": [
 			"UNDEAD",
 			"ILLAGER"
 		]
 	}
]
```

| [Previous - Dimension Water Vaporizes](https://github.com/Tmtravlr/LootOverhaul/wiki/Loot%20Conditions%20-%20Dimension%20Water%20Vaporizes) | [Back](https://github.com/Tmtravlr/LootOverhaul/wiki/Home) | [Next - Entity Variable](https://github.com/Tmtravlr/LootOverhaul/wiki/Loot%20Conditions%20-%20Entity%20Variable) |
| --- |:----:| ---:|