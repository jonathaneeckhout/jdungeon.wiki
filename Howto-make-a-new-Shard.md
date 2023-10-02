# Guideline to making a new Shard
This guide will walk you through the process of creating a new JDungeon map or modifying an existing one. The fundamental idea behind a map is that it should function as an independent, self-contained island known as a "shard." If you're embarking on the task of crafting an entirely new map, the best approach is to begin with a simple pen-and-paper sketch, outlining the map's general layout without delving into intricate details. Once you're satisfied with the overall layout, you can break the larger map into smaller sections. These map areas can take the form of small camps, towns, forests, or any discrete location within the map. The key principle for these sections is to start with a broad layout and refine the finer points later. All these sections are integral parts of the map and should be connected through a network of roads, paths, canyons, and similar features.

To summarize:

* Each map is conceived as an isolated island.
* Each map comprises smaller, interconnected areas.
* These areas are linked through roads, paths, and other elements.

# How to create a new map
To create a new map, follow this layout structure:
* World -> Root object (JWord class)
  * Entities -> Node2D containing all entities used for map development
    * Enemies -> Node2D containing all enemies
    * NPCs -> Node2D containing all NPCs
    * Map -> Node2d containing all map related stuff (tilemaps, static bodies, ...)
      * Ground -> TileMap base layer (the ground, roads, water, ...)
      * Areas -> Node2D containing all the areas

Construct this hierarchical structure and attach a script to the World node that extends the JWorld class.

In the "ready" function, ensure that you inform the JWorld class about the locations of specific entities before invoking its "super" function.

``` python
extends JWorld

...

func _ready():
	map_to_sync = $Entities/Map
	enemies_to_sync = $Entities/Enemies
	npcs_to_sync = $Entities/NPCs

	super()

	# To avoid duplicates, remove these placeholders, they are only used in the editor
	$Entities.queue_free()
...

```

Organize all your enemies and NPCs in their respective categories under the nodes "Enemies" and "NPCs," respectively.

When working with the Ground TileMap, utilize the 'res://data/tileset/atlas.tres' Tile Set. This particular tile set is the one employed in JDungeon and is composed from the LPC tile sets. Additionally, make certain to adjust the scale to 2.0. Keep the "ysort" feature disabled, but configure the Z Index to -2 to ensure that it remains positioned beneath all other areas. This Ground node can be used to make the general shape of the map with its interconnections between different areas.

In the "Areas" node, ensure that the "Ysort" feature is activated. This is important to enable the capability for characters to walk behind objects such as buildings and trees when their positions are lower.

The $Entities.queue_free() at the end of the ready function is to make sure that you do not get duplicate entities in your game.


# How to create a new map area
To create a new map area, follow this layout structure:
* Area Name -> Name this Node2D to the name of your area
  * Base -> TileMap -> Node used for ground, roads, grasses, and other walkable elements.
  * Entities - > Node2D
    - Objects -> TileMap
    - Buildings -> Node2D
    - ... -> Extend as needed to suit your requirements.

Ensure that you remember to apply a scale of 2.0 to all TileMaps using the 'res://data/tileset/atlas.tres' Tile Set. Activate the "ysort" feature for all nodes except the Base Node. For the Base node, set its Z Index to -1.