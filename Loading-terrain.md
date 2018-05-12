This page details how to use the `res/LTerrain.xml` to define different types of terrain, so we can call them in the world file using the `setTerrain`-command.

The LTerrain.xml.xml file contains a database of known terrain, and keeps the details of each terrain stored. This includes data about what sprite to draw.

A terrain definition, for grass with a dirt patch, could look like this:

```
<terrain name="GRASS_DIRTPATCH">
	<imageName>grass_dirtpatch</imageName>
</terrain>
```

The `name`-attribute in the root tag is the name of the terrain, to be referenced in a world file.

The `imageName`-tag contains the name of the sprite to draw, on the tiles-atlas (res/graphics_packed/tiles/tilepack.atlas).


***
Using this terrain for one tile in a world, would look like this: `setTerrain		9	5	GRASS_DIRTPATCH`
***