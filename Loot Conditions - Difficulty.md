# Loot Conditions - Difficulty

## Structure:

| Property | Type | Description |
| --- | ---- | ----------- |
| difficulty | String or String List | The game difficulty. Valid options are hardcore, hard, normal, easy, peaceful. (Optional, must have this or regional) |
| regional | Float or Float Range | The regional difficulty (Optional, must have this or difficulty) |

## Description:

Will pass if the game is in this difficulty. Known values are 'peaceful',
'easy', 'normal', 'hard', and 'hardcore'. 
You can also check the additional difficulty based on area (the 'regional difficulty'
https://minecraft.gamepedia.com/Difficulty#Regional_difficulty). For the regional
difficulty, you can use both min and max, or leave one out.

Example Usage: (applies if the difficulty is peaceful)
```json
"conditions": [
	{
		"condition": "lootoverhaul:difficulty",
		"difficulty": "peaceful"
	}
]
```
Or: (applies if the difficulty is greater than easy)
```json
"conditions": [
	{
		"condition": "lootoverhaul:difficulty",
		"difficulty": [
			"normal",
			"hard",
			"hardcore"
		]
	}
]
```
Or: (checks for regional difficulty of at least 2)
```json
"conditions": [
	{
		"condition": "lootoverhaul:difficulty",
		"regional": {
			"min": 2.0
		}
	}
]
```

|  |  |  |
| --- |:----:| ---:|
| [Previous - Command](https://bitbucket.org/Tmtravlr/loot-overhaul/wiki/Loot%20Conditions%20-%20Command) | [Back](https://bitbucket.org/Tmtravlr/loot-overhaul/wiki/Home) | [Next - Dimension](https://bitbucket.org/Tmtravlr/loot-overhaul/wiki/Loot%20Conditions%20-%20Dimension) |