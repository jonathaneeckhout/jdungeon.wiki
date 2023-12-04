# Guideline to making new map chunks
Welcome to the guide on crafting a new shard for JDungeon! The underlying concept in the realm of JDungeon revolves around the formation of distinct shards, each functioning as an autonomous and self-contained island within the game world. The core structure involves a central shard that remains fixed, while additional shards interconnect with the main one through designated transportation methods such as a dock.

Every Shard is comprised of a collection of unalterable map chunks interconnected by portals. To ensure optimal server performance, each map chunk operates on a dedicated server instance, effectively distributing the server load.

This tutorial will delve into the intricacies of generating a new map chunk, serving as the foundational building block for the expansive and immersive world of JDungeon. Follow the steps outlined here to seamlessly integrate your custom map into the game universe. Let's embark on the journey of bringing your unique vision to life within the JDungeon landscape.

## How to create a new map chunk
To generate a map chunk, utilize the Godot editor to craft a distinct Node2D scene.
Here you can see an example of a map chunk's scene tree.

* BaseCamp(World) -> Root node of your chunk which should inherit the World class
  * Entities(Node2D) -> Grouping for all entities that should be synced from server to client
    * Enemies(Node2D) -> Enemies to be synced from server to client
    * NPCs(Node2D) -> NPCs to be sycned from server to client
    * Map(Node2D) -> The map used by server and client. 
      * Ground(TileMap) -> The ground layer, ground tiles, paths, ect
      * Deco(TileMap) -> Items on top of the ground, buildings, plants, ...
  * PlayerRespawnLocations(Node2D) -> Node grouping all the locations a player can spawn upon when died
  * Portals(Node2D) -> Node group of all portals to interconnect servers with eachother

![world_layout](https://github.com/jonathaneeckhout/jdungeon/assets/44840503/4f0ded44-d102-4ab3-b286-4ae2b9942db2)

This scene, inheriting from the World class, can be exemplified with the provided code snippet found here: 

``` python
extends World

func _ready():
	map_to_sync = $Entities/Map
	enemies_to_sync = $Entities/Enemies
	npcs_to_sync = $Entities/NPCs
	player_respawn_locations = $PlayerRespawnLocations
	portals_to_sync = $Portals

	super()

	# To avoid duplicates, remove these placeholders, they are only used in the editor
	$Entities.queue_free()

```

The visual representation of the map chunk is achieved through the utilization of tilemaps. Ensure that the tilemap is configured with a scale of 2.0, matching the scale of the employed tileset. 

![tilemap_settings](https://github.com/jonathaneeckhout/jdungeon/assets/44840503/032d2146-ee7b-4b9b-938f-2cb94d2a7af1)

Maintain a map size of 128 x 128 tiles to establish the appropriate dimensions for the map chunk as shown on the image below.

![map_size](https://github.com/jonathaneeckhout/jdungeon/assets/44840503/df8f2725-b74e-4dfe-8ee1-e24a61c40313)

An important thing to do is to fill the edges and corner with an impenetrable tile to make sure on entities can move outside of the map.

![no_passage](https://github.com/jonathaneeckhout/jdungeon/assets/44840503/3554b44e-2c7b-457d-b0be-729d206eb523)

Now it is time to get creative and create the map chunk as you want using the tiles.

If you want to add enemies and NPCs make sure to add them under the correct nodes.

![example_enemies](https://github.com/jonathaneeckhout/jdungeon/assets/44840503/f6ed8ecf-f447-411d-8b4c-24ae7c18fc7b)
![example_npcs](https://github.com/jonathaneeckhout/jdungeon/assets/44840503/2f4f3e44-ceb3-4e85-a967-473cebc80ef6)

Make sure to respect the Y sort of objects and test the map before pushing a PR.

