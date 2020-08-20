<img src="https://i.imgur.com/ztfIWMy.png" width=400px align="right"/>

> *The Alchemists produce magical potions from pools of blue and red slime.  You can go through these pools, but you cannot move from a blue pool to a red pool or vice versa.*

The **Alchemist Lab** is a land unlocked from the start of the game.  In the Alchemist lab almost all tiles are **slime**, which comes in two colors, red and blue. Moving from one color to the other is not allowed. Tiles that have an item (an [orb](https://github.com/zenorogue/hyperrogue/wiki/Orbs) or treasure) do not have slime.  Picking up the item causes the tile to become the slime color of the player's previous tile.

The treasure is **Elixir of Life**, which is yellow and triangular (represented by `!` in ASCII), and the native orb is the [Orb of Speed](https://github.com/zenorogue/hyperrogue/wiki/Orbs#Speed).  The only native enemy is the [Slime Beast](https://github.com/zenorogue/hyperrogue/wiki/Alchemist-Lab#Slime-Beast).

# Unlocks
The Alchemist Lab is a basic land, so it is always unlocked.

10 Elixir of life are required from the **Alchemist Lab** in order to access [Reptiles](https://github.com/zenorogue/hyperrogue/wiki/Reptiles), the [Jelly Kingdom](https://github.com/zenorogue/hyperrogue/wiki/Jelly-Kingdom), and the [Volcanic Wasteland](https://github.com/zenorogue/hyperrogue/wiki/Volcanic-Wasteland).

# Monsters

## Slime Beast

<img src="https://i.imgur.com/JXWwjd6.png" width=300px align="right"/>

The **Slime Beast** is the only enemy native to the **Alchemist Lab**.  It comes in different colors although only 2 (red and blue) are accessible through normal play.

A slime beast's color is determined by the color it is standing on.  It will be red if it is standing on [red slime](https://github.com/zenorogue/hyperrogue/wiki/Walls#slime), blue if it is standing on [blue slime](https://github.com/zenorogue/hyperrogue/wiki/Walls#slime) and [colorless](Alchemist-Lab#Slime-Beast#Colorless-Slime-Beast) if it is standing on anything else.  A slime beast will never move from on color to another or to a tile without slime.  A slime beast will also not move into a tile with an item even if the slime color is correct.  If the tile beneath a slime beast changes it's color will change too.

When a slime beast is killed it will change nearby tiles to be the same as the tile it was standing on.  For example a blue slime beast will change nearby tiles to be blue slime.  This will destroy any items as well.

### Colorless Slime Beast

<img src="https://i.imgur.com/yaDan7a.png" width=300px align="right"/>

Colorless slime beasts are slime beasts that are on tiles that do not have blue slime or red slime.  This can be anything from no wall to [trapdoors](https://github.com/zenorogue/hyperrogue/wiki/Walls#Trapdoor) to [ladders](https://github.com/zenorogue/hyperrogue/wiki/Walls#Ladder).  The slime beast will be still have a different color depending on the type of wall it is on.

Colorless slime beasts cannot be obtained through normal play but they can be made using the map editor.  This can be done by either adding a slime beast to an existing wall (`m`-`s`-`6` or `m`-`slime`-`1`) or adding a wall to an existing slime beast (`w`).

Colorless slime beasts will not move, but can attack the player.  When killed they will destroy items and change nearby tiles to match the wall they were standing on, with the exception of a few wall types ([chasm](https://github.com/zenorogue/hyperrogue/wiki/Walls#chasm), [fire](https://github.com/zenorogue/hyperrogue/wiki/Walls#fire), etc.).