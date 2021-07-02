Obsidian has a system for adding and removing fuel sources for the game. The system is pretty simple, here is some examples:

If we have a file like this 
`content\example\fuel_sources\add_vanilla_item.json`
and the content of the file was: 
```json
{
  "item": "minecraft:vanilla_item",
  "burn_time": 100
}
```
then it would add the spesified item with the spesified burn time to the game.


But, if we have a file like this 
`content\example\fuel_sources\add_vanilla_tag.json`
and the content of the file was: 
```json
{
  "tag": "minecraft:vanilla_tag",
  "burn_time": 100
}
```
then it would add the spesified tag with the items inside of it with the spesified burn time to the game.