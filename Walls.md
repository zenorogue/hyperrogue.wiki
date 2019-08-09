**Walls** are special tiles that appear in the game. They usually block movement, and some do special things

### Chasm
Chasms are walls that appear in a lot of lands. They block movement, but you can push pushable monsters into them. They are made when a [trapdoor](https://github.com/zenorogue/hyperrogue/wiki/Walls#trapdoor) is walked on. Appears in [Land of Eternal Motion](https://github.com/zenorogue/hyperrogue/wiki/Land-of-Eternal-Motion), [Zebra](https://github.com/zenorogue/hyperrogue/wiki/Zebra), [Palace](https://github.com/zenorogue/hyperrogue/wiki/Palace), [Reptiles](https://github.com/zenorogue/hyperrogue/wiki/Reptiles), [Windy Plains](https://github.com/zenorogue/hyperrogue/wiki/Windy-Plains), [Dragon Chasms](https://github.com/zenorogue/hyperrogue/wiki/Dragon-Chasms), and [Irradiated Field](https://github.com/zenorogue/hyperrogue/wiki/Irradiated-Field)

### Great Wall
Great walls are basic walls that block movement and occur along the borders of all lands except for [aquatic lands](aquatic-lands) and the [Crossroads IV](https://github.com/zenorogue/hyperrogue/wiki/Hub-lands#crossroads-iv), with small gaps in the border wall.

### Ice Wall
Ice walls are basic walls that block movement, but melt into empty space if their temperature rises above zero. Appears in [Icy Land](https://github.com/zenorogue/hyperrogue/wiki/Icy-Land) and [Blizzard](
https://github.com/zenorogue/hyperrogue/wiki/Blizzard)

### Living Wall and Living Floor
Living walls and Living floor are special walls that appear in the [Living Cave](https://github.com/zenorogue/hyperrogue/wiki/Living-Cave) and the [Emerald Mine](https://github.com/zenorogue/hyperrogue/wiki/Emerald-Mine). Living wall is impassible and living floor is passable. Living wall turns into living floor if there are more floor tiles than wall tiles, and living floor turns into wall if there are more wall tiles than floor tiles.

### Pressure Plate
<img src="https://i.imgur.com/3hFwDV1.png" width=400px align="right"/>

Pressure plates are a non-blocking wall type. There are two types of pressure plates, opening plates and closing plates. When stepped on opening plates are green and will open doors that have any tile up to three tiles away from the plate, while closing plates will close the doors in the same fashion.

They appear in the [Palace](https://github.com/zenorogue/hyperrogue/wiki/Palace) and the [Dungeon](https://github.com/zenorogue/hyperrogue/wiki/Dungeon).


### Sea Border
Sea Borders Behave exactly the same as great walls, except that they generate on the borders between aquatic lands and have alternating one or two cell wide gaps between each wall.

### Slime

#### Red and Blue
The Red and Blue Slimes are a non-blocking wall type unique to the [Alchemist Lab](https://github.com/zenorogue/hyperrogue/wiki/Alchemist-Lab).

<img src="https://media.giphy.com/media/ZF3vASU26NxAYsoyt9/giphy.gif" width=200px align="right"/>

The player and non-flying monsters cannot move from red slime to blue slime or vice versa, unless the start or destination tile has an item.  If the player moves into an item on a slime tile the slime on the destination will be replaced with the wall the player moved from.  This will usually be another slime however since [Elixir of Life](https://github.com/zenorogue/hyperrogue/wiki/Alchemist-Lab) can spawn on the edges of the Alchemist Lab it will occasionally be another wall.

Since you can move to a different slime color if your source is an item, a [Dead Orb](https://github.com/zenorogue/hyperrogue/wiki/Orbs#Dead), can be placed to switch between colors.

When a red or blue slime is destroyed by an orb such as the [Orb of Flash](https://github.com/zenorogue/hyperrogue/wiki/Orbs#Flash), the [Orb of Storms](https://github.com/zenorogue/hyperrogue/wiki/Orbs#Storms) or the [Orb of Freedom](https://github.com/zenorogue/hyperrogue/wiki/Orbs#Freedom).  It will become the same wall the player is standing on if that wall is Red or Blue Slime and will flip color between red and blue otherwise.

#### Green and Yellow

The Green and Yellow slimes are a non-blocking wall type that does not occur through normal play.  Both render and behave identical to no wall.

### Trapdoor
Trapdoors are non-blocking walls that turn into [chasms](https://github.com/zenorogue/hyperrogue/wiki/Walls#chasm) when stepped on. Appears in [Land of Eternal Motion](https://github.com/zenorogue/hyperrogue/wiki/Land-of-Eternal-Motion), [Zebra](https://github.com/zenorogue/hyperrogue/wiki/Zebra), [Palace](https://github.com/zenorogue/hyperrogue/wiki/Palace), and [Irradiated Field](https://github.com/zenorogue/hyperrogue/wiki/Irradiated-Field)

### Tree
Trees come in three types: small, big, and indestructable. Small trees get cut down in one hit, big trees get cut down in two hits, and indestructable trees cannot be cut down. Trees appear in [Warped Coast](https://github.com/zenorogue/hyperrogue/wiki/Warped-Coast), [Carribean](https://github.com/zenorogue/hyperrogue/wiki/Carribean), [Dry Forest](https://github.com/zenorogue/hyperrogue/wiki/Dry-Forest), [Overgrown Woods](https://github.com/zenorogue/hyperrogue/wiki/Overgrown-Woods), [Galapagos](https://github.com/zenorogue/hyperrogue/wiki/Galapagos), [Haunted Woods](Haunted-Woods) and [Irradiated Field](https://github.com/zenorogue/hyperrogue/wiki/Irradiated-Field)

### Warp Gate
Warp gates are impassable walls that occur along openings in Great Walls and Sea Borders in the [Warped Coast and Warped Sea](Warped-Coast) respectively. They prevent the player character from moving between the hexagonal entry cell to an adjacent triangular cell, as that would be diagonal movement.