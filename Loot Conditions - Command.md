# Loot Conditions - Command

## Structure:

| Property | Type | Description |
| --- | ---- | ----------- |
| command | String or String List | The command or commands to run. |

## Description:

Will pass if a command runs successfully

Example Usage: (tests for a player who has died at least 100 times assuming you have a scoreboard objective called deaths)
```json
"conditions": [
	{
		"condition": "lootoverhaul:command",
		"command": "testfor @a[r=16,score_deaths_min=100]"
	}
]
```
Or you could give it a list of commands: (tests for a player at least level 30 or a creeper nearby)
```json
"conditions": [
	{
		"condition": "lootoverhaul:command",
		"command": [
			"testfor @a[lm=30,r=32]",
			"testfor @e[type=minecraft:creeper,r=32]"
		]
	}
]
```

| [Previous - Block State](https://github.com/Tmtravlr/LootOverhaul/wiki/Loot%20Conditions%20-%20Block%20State) | [Back](https://github.com/Tmtravlr/LootOverhaul/wiki/Home) | [Next - Difficulty](https://github.com/Tmtravlr/LootOverhaul/wiki/Loot%20Conditions%20-%20Difficulty) |
| --- |:----:| ---:|