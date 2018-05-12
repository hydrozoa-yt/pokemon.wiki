This page details how to use the `res/LWorldObjects.xml` to define world objects, so we can call them in the world file, using the `addObj`-command.

The LWorldObjects.xml file contains a database of known world objects, and keeps the details of each object stored. This includes data about what sprite to draw, how big to draw it, and how many tiles the object occupies.

An object definition, for a small house, could look like this:

```
<obj name="SMALL_HOUSE">
		<imageName>small_house</imageName>
		<size x="5f" y="5f" />
		<tiles>
			<tile x="0" y="0" />
			<tile x="1" y="0" />
			<tile x="2" y="0" />
			<tile x="4" y="0" />
			<tile x="0" y="1" />
			<tile x="1" y="1" />
			<tile x="2" y="1" />
			<tile x="3" y="1" />
			<tile x="4" y="1" />
			<tile x="0" y="2" />
			<tile x="1" y="2" />
			<tile x="2" y="2" />
			<tile x="3" y="2" />
			<tile x="4" y="2" />
		</tiles>
</obj>
```

The `name`-attribute in the root tag is the name of the object, to be referenced in a world file.

The `imageName`-tag contains the name of the sprite to draw, on the tiles-atlas (res/graphics_packed/tiles/tilepack.atlas).

The `size`-tag has attributes for how large the object is to be drawn. Notice that these are floats - fractions of tiles are allowed!

The `tiles`-tag contains child tags, each defining a tile which is occupied by the object. These are relative to the objects placement in the world, and as such coord `(0,0)` references the tile the object was placed on. Negative values are allowed here.


***


Placing this object in a world, would look like this:
`addObj			4	14	SMALL_HOUSE`


***
