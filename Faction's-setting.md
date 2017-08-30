Multiple settings are available in order to custom your mod experience : 

* **The immunity level** (*immunity_level*, default : 5) : it's an integer, if the faction's level is under the immunity level, players are immunized in the claims of this faction.
* **The maximum length for the faction's description** (*factionDescriptionMaxLength*, default : 50) : it's an integer, if the length of the description of a faction is higher than the specified one, it will be truncated.
* **The maximum length for the faction's name** (*factionNameMaxLength*, default : 15) : it's an integer, a faction can't be created if the length of its name is higher than the specified one.
* **The maximum of damages a faction can have** (*maxFactionDamages*, default : 15) : it's an integer, the damages of a faction can't exceed the specified number.
* **The damages needed to unclaim the chunk of an other faction** (*damagesNeededToCounterClaim*, default : 5) : it's an integer, you can unclaim the chunk of a faction if the damages of the faction are equal to or higher than the specified number.
* **The delay before any teleportation** - including home - (*teleportationDelay*, default : 10) : the time the player has to wait before the teleportation.

All these settings need to be defined as child in the root element of the configuration file. The configuration can be found at `[server-directory]/config/factionmod/configuration.json`. Open this file, it respects the JSON format, add the settings like this : 
```
{
	"immunity_level": 5,
	"factionDescriptionMaxLength": 50,
	"factionNameMaxLength": 15,
	"maxFactionDamages": 15,
	"damagesNeededToCounterClaim": 5,
	"teleportationDelay": 10
}
```

You can configure the amount of experience a faction earns in the pre-defined situations : 
* **When a player kills the Ender Dragon** (*kill_dragon*, default : 2000) : it's the amount of experience a player earns for his faction if he kills the Ender Dragon.
* **When a player kills a Wither Skeleton** (*kill_wither_skeleton*, default : 3) : it's the amount of experience a player earns for his faction if he kills a Wither Skeleton.
* **When a player kills a Wither** (*kill_wither*, default : 400) : it's the amount of experience a player earns for his faction if he kills a Wither.
* **When a player kill a player of an other faction** (*kill_enemy*, default : 7) : it's the amount of experience a player earns for his faction if he kills a player of an other faction (the player who is killed has to have a faction).

In the same configuration file, you can add a *exp* child object to the root and add these settings to this object, example : 
```
{
	"exp": {
		"kill_dragon": 2000,
		"kill_wither_skeleton": 3,
		"kill_wither": 400,
		"kill_enemy": 7
	}
}
```

The factions have a chest to protect items, you can black-list item from this chest. To black-list an item you have to know his registry name, example : `minecraft:stone` for the stone, you have specified the domain and the path. After that, in the configuration file, create a child array to the root object with the name *unvalidItems* and add registry names to the array. Example : 
```
{
	"unvalidItems": ["minecraft:stone", "minecraft:dirt"]
}
```
NB : if an item is already in the chest an you black-list it, it won't be removed from the chest.