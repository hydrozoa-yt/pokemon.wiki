When starting up, the game searches through res/worlds/ for .txt files to parse as worlds. There is 1 world per file. After loading, a World is stored in a HashMap inside the GameScreen.

The first line of the file must follow this syntax:

`string_worldname		int_worldSizeX	int_worldSizeY				int_flyLocX	int_flyLocY`

From there, each line can contain one command. If a line begins with "//", it is not parsed.

Here is a list of the currently implemented commands:
* fillTerrain
* setTerrain
* addFlowers
* addRug
* addObj
* addTree
* addDoor
* teleport
* unwalkable

## fillTerrain
`fillTerrain	TERRAIN`

Fills up the world with the selected terrain. Valid values for _TERRAIN_ can be found in the enum [com.hydrozoa.pokemon.model.TERRAIN.java](https://github.com/hydrozoa-yt/pokemon/blob/master/src/com/hydrozoa/pokemon/model/TERRAIN.java).

## setTerrain
`setTerrain	x	y	TERRAIN`

Sets the terrain on a specific tile coord. 

## addObj
`addObj		x	y	LWorldObject_name`

Adds a game object to the specified tile coord. For objects that are bigger than 1 x 1, the tile will be the lower left of the object. Valid values for _LWorldObject_name_ can be found in [res/LWorldObjects.xml](https://github.com/hydrozoa-yt/pokemon/blob/master/res/LWorldObjects.xml)

See the prepackaged worlds for more examples on how to use these commands. Implementation of each command can be found in WorldLoader.java