# Loot Conditions - Biome Type

## Structure:

| Property | Type | Description |
| --- | ---- | ----------- |
| biome_type | String or String List | The forge biome types (like SANDY, HILLS, LUSH, etc.) |

## Description:

Will pass if in one of these biome types, as defined in {@link BiomeDictionary.Type}.
For a list of what biomes have what biome types, see config/Loot Overhaul/Useful Info/Biomes.txt

Example Usage: (only applies if in a biome considered spooky, dead, or nether)
```json
"conditions": [
	{
		"condition": "lootoverhaul:biome_type",
		"biome_type": [
			"SPOOKY",
			"DEAD",
			"NETHER"
		]
	}
]
```
Or use 'biome_type' with a single biome type: (applies in any sandy biomes (like deserts))
```json
"conditions": [
	{
		"condition": "lootoverhaul:biome_type",
		"biome_type": "SANDY"
	}
]
```

| [Previous - Temperature](https://github.com/Tmtravlr/LootOverhaul/wiki/Loot%20Conditions%20-%20Temperature) | [Back](https://github.com/Tmtravlr/LootOverhaul/wiki/Home) | [Next - Block State](https://github.com/Tmtravlr/LootOverhaul/wiki/Loot%20Conditions%20-%20Block%20State) |
| --- |:----:| ---:|