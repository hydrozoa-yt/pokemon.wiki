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

See the prepackaged worlds for examples on how to use these commands. Implementation of each command can be found in WorldLoader.java