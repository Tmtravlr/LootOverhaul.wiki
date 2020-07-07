# New Loot Types - Loot Entity

## Structure:

| Tag | Type | Description |
| --- | ---- | ----------- |
| EntityTag | String | The tag for the entity to spawn. Put the entity's id in this tag as if this were a spawn egg. |

## Description:

This item will turn into an entity as soon as it enters the world.

Example Usage: Dropping a silverfish

```json
 {
 	"type": "item",
 	"name": "lootoverhaul:loot_entity",
  	"weight": 1,
 	"functions": [
 		{
 			"function": "set_nbt",
 			"tag": "{EntityTag:{id:\"minecraft:silverfish\"}}"
 		}
 	]
 }
```

Example Usage: Dropping a chest minecart with dungeon loot

```json
 {
 	"type": "item",
 	"name": "lootoverhaul:loot_entity",
  	"weight": 1,
 	"functions": [
 		{
 			"function": "set_nbt",
 			"tag": "{EntityTag:{id:\"minecraft:chest_minecart\", LootTable:\"minecraft:chests/simple_dungeon\"}}"
 		}
 	]
 }
```

| No Previous | [Back](https://github.com/Tmtravlr/LootOverhaul/wiki/Home) | [Next - Loot Block](https://github.com/Tmtravlr/LootOverhaul/wiki/New%20Loot%20Types%20-%20Loot%20Block) |
| --- |:----:| ---:|