# New Loot Types - Loot Command

## Structure:

| Tag | Type | Description |
| --- | ---- | ----------- |
| Command | String or List of Strings | Single command to run or a list of commands. |
| Sender | String | Selector for who should run the command, like @p. Can be set by the [Replace NBT](https://github.com/Tmtravlr/LootOverhaul/wiki/Loot%20Functions%20-%20Replace%20NBT) function as well. (Optional) |

## Description:

This item will run a command as soon as it enters the world.

Example Usage: Sending a global message to all players (from the server)

```json
 {
 	"type": "item",
 	"name": "lootoverhaul:loot_command",
  	"weight": 1,
 	"functions": [
 		{
 			"function": "set_nbt",
 			"tag": "{Command:\"tellraw @a \\\"The wither has been defeated!\\\"\"}"
 		}
 	]
 }
```

Example Usage: Teleports the looting (or killing) entity up 2 blocks and gives them a piece of coal.

```json
 {
 	"type": "item",
 	"name": "lootoverhaul:loot_command",
  	"weight": 1,
 	"functions": [
 		{
 			"function": "set_nbt",
 			"tag": "{Sender:\"#looter\",Command:[\"tp ~ ~2 ~\",\"give #looter coal\"]}"
 		},
 		{
 			"function": "lootoverhaul:replace_nbt",
 			"replace": "#looter",
 			"uuid": "looter"
 		}
 	]
 }
```

| [Previous - Loot Fill](https://github.com/Tmtravlr/LootOverhaul/wiki/New%20Loot%20Types%20-%20Loot%20Fill) | [Back](https://github.com/Tmtravlr/LootOverhaul/wiki/Home) | [Next - Loot Effect](https://github.com/Tmtravlr/LootOverhaul/wiki/New%20Loot%20Types%20-%20Loot%20Effect) |
| --- |:----:| ---:|