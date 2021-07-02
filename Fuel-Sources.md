Obsidian has a system for adding and removing fuel sources for the game. The system is pretty simple, here is some examples:

**Adding Fuel Sources**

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

**Removing Fuel Sources**

If we have a file like this 
`content\example\fuel_sources\remove_vanilla_item.json`
and the content of the file was: 
```json
{
  "item": "minecraft:vanilla_item"
}
```
then it would remove the spesified item from the game.

But, if we have a file called 
`content\example\fuel_sources\remove_vanilla_tag.json`
and the content of the file was: 
```json
{
  "tag": "minecraft:vanilla_tag"
}
```
then it would remove the spesified tag with the items inside of it from the game.

You can also remove a fuel source if the file name includes _item or _tag and the file is empty