Currently each mission consists of a GridMap that has several TileMaps as child objects. 

Currently the Tile types are:
- Walkable (Regular space that can be used to walk on)
- NonWalkable (Space that cannot be traversed)
- MissionEnd (Tile designated to end the mission)
- Transition_X (Tile designated to move the player to another TileMap, where X is the destination tile map index)
- Spawn_X (Tile designated as the destination of the previously mentioned Transition Tile, where X is the origin tile map index. 0 is for mission start position)
- Battle_YYYY (Tile designated as a battle. YYYY is the name of the enemy, this will also spawn the enemy sprite on the map)
- Item_ZZZZ (Tile designated as an item that can be picked up. ZZZZ is the name of the item)
- Action_CCCC_(Left/Right) (Tile designated as area where an item can be used. CCCC is the name of the item needed, Left or Right will indicate what direction the action is pointing, if no direction is needed, leave out. This will spawn the swirling animation on the map) 
- Animate_CCCC_(Left/Right) (Tile designated as area where the player needs to be animated in a specific way. CCCC is the name of the animation needed, Left or Right will indicate what direction the animation is pointing, if no direction is needed, leave out.)
