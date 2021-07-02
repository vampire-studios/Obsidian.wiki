Obsidian has a system for adding and removing fuel sources for the game. The system is pretty simple, here is some examples:

This would add a new item:
`content\example\fuel_sources\add_vanilla_item.json`
```json
{
  "item": "minecraft:vanilla_item",
  "burn_time": 100
}
```

This would add a new tag:
`content\example\fuel_sources\add_vanilla_tag.json`
```json
{
  "tag": "minecraft:vanilla_tag",
  "burn_time": 100
}
```