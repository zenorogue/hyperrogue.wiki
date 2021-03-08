<img src="https://cdn.discordapp.com/attachments/400935115418501122/818479659553259590/hqshot.png" width=400px align="right"/>

The **Living Cave** is one of the starter lands, unlocked at the start of the game. It is a land dominated by an ever-shifting pattern of floor and wall tiles which acts as a simple cellular automaton. The treasure in this land is **Gold** (represented by `$` in ASCII), and the native orb is the **Orb of Life**, with the **Orb of Earth** as a secondary.

# Unlocks

Collecting 10 Gold in the Living Cave and 60 treasures overall unlocks the [Dead Cave](https://github.com/zenorogue/hyperrogue/wiki/Dead_Cave). Collecting 5 Gold counts towards unlocking the [Emerald Mine](https://github.com/zenorogue/hyperrogue/wiki/Emerald_Mine).

Killing a Rock Troll counts towards unlocking [Trollheim](https://github.com/zenorogue/hyperrogue/wiki/Trollheim).

# Features

Every tile in the Living Cave is either a living floor or a living wall, initially generated randomly. Each turn, every tile changes its type to match the majority surrounding it. Items (such as Gold and Orbs) count as 3 floors, while dead Rock Trolls count as 5 walls.

# Native Enemies

* **Goblin**: The basic-AI enemy of the land. Goblins simply chase the player.
* **Rock Troll**: A type of troll. Rock Trolls behave as basic enemies, but killing one leaves behind a wall which has special interactions with the Living Cave walls.
* **Seep**: A monster which only moves through walls; behaves as a basic enemy otherwise.