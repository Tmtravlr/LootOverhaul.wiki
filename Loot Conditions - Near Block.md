# Loot Conditions - Near Block

## Structure:

| Property | Type | Description |
| --- | ---- | ----------- |
| radius | Integer | The radius to search for the block. |
| block | String or String List | Possible block names to be near. (Optional) |
| meta | Float, Float Range, or Float List | The metadata of the blocks. (Optional) |
| state | Object | The state of the blocks, as a json object. (Optional) |

## Description:

Will pass if the blocks are found within the given radius

Example Usage: Within 0 blocks of (so inside) water or lava
```json
"conditions": [
 	{
 		"condition": "lootoverhaul:near_block",
 		"block": [
 			"minecraft:flowing_water",
 			"minecraft:water",
 			"minecraft:flowing_lava",
 			"minecraft:lava"
 		],
 		"radius": 0
 	}
]
```
Or a single block: Within 5 blocks of mossy cobblestone
```json
"conditions": [
 	{
 		"condition": "lootoverhaul:near_block",
 		"block": "minecraft:mossy_cobblestone",
 		"radius": 5
 	}
]
```
Or a block with metadata: Beside a dispenser facing upwards
```json
"conditions": [
 	{
 		"condition": "lootoverhaul:near_block",
 		"block": "minecraft:dispenser",
 		"meta": 1,
 		"radius": 1
 	}
]
```
Or a block with a range of metadata: Near wheat, carrot, or potato crops that are at least halfway grown
```json
"conditions": [
 	{
 		"condition": "lootoverhaul:near_block",
 		"block": [
 			"minecraft:wheat",
 			"minecraft:carrots",
 			"minecraft:potatoes"
 		],
 		"meta": {
 			"min": 4
 		},
 		"radius": 6
 	}
]
```
Or a list metadata: Near oak or dark oak planks
```json
"conditions": [
 	{
 		"condition": "lootoverhaul:near_block",
 		"block": "minecraft:planks",
 		"meta": [
 			0,
 			5
 		],
 		"radius": 6
 	}
]
```
Or a block with a block state: Next to a dispenser facing upwards
```json
"conditions": [
 	{
 		"condition": "lootoverhaul:near_block",
 		"block": "minecraft:dispenser",
 		"state": {
 			"facing": "up"
 		},
 		"radius": 1
 	}
]
```
Or only a block state: Next to any purple or pink block (wool, terracotta, concrete, etc.)
```json
"conditions": [
 	{
 		"condition": "lootoverhaul:near_block",
 		"state": {
 			"color": [
 				"purple",
 				"pink"
 			]
 		},
 		"radius": 1
 	}
]
```

| [Previous - NBT Matches](https://github.com/Tmtravlr/LootOverhaul/wiki/Loot%20Conditions%20-%20NBT%20Matches) | [Back](https://github.com/Tmtravlr/LootOverhaul/wiki/Home) | [Next - Not](https://github.com/Tmtravlr/LootOverhaul/wiki/Loot%20Conditions%20-%20Not) |
| --- |:----:| ---:|