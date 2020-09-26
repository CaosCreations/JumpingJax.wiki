# This is the GDD for Jumping Jax. Written by Levente Biro and Sabien Jarmin. 
## 1. Introduction
Jumping Jax is a 3D open-source platformer game using Unity. The game focuses around two main elements: Bunnyhopping and platforming. The game will be set in the far future, personal space and public space is blended. The player and his dog go on an adventure of hide-and-seek.

## 2. Gameplay mechanics
### 2.1 Gameplay mechanics:
There will be two main styles of progressing through the game:
+ Platforming (segments with vertical movement)
+ Bunnyhopping (segments with horizontal movement)
+ Portals
+ Making custom levels

### 2.2 Gameplay mechanic: Portal:
Portals allow the player to teleport instantly by walking through a portal on one wall, and out the portal placed on another wall.
- A player can shoot one portal through another
- Portal's preserve the player's momentum
- Portal's can teleport other objects besides the player
- Players cannot create a portal while inside of another portal
#### 2.2.1 Portal technical description: 
Portals have the following properties
- Left click always placed the Blue Portal (unless it is re-bound to a different hotkey). Pink Portal is placed with right click
- Portals can only be placed on `Portal Walls`, or more specifically, objects with the Tag `PortalWall` and the Layer `PortalWall`.

### 2.3 Gameplay mechanic: Making custom levels:
+ The player will be allowed to create custom levels using a built-in editor, and then post them on the Steam Workshop of Jumping Jax.
#### 2.3.1 Level editor technical description:
+ SABIEN WRITE SOMETHING HERE

### 2.3 Main objectives
+ The player's main objective is to catch their dog. The dog has access to the game mechanic portals from the beginning, however the player will only able to access them later in the game.

### 2.2 Gameplay objectives
1. Progress from checkpoint to checkpoint using the appropriate style.
2. Collect dogbones that don't really do anything, but they are cool!
3. Repeat until all 25 levels are complete.

## 3. Setting
The game will be set in the downtown area of a big cyberpunk city. The player will start from his home, then work his way up towards the top of the biggest skyscraper in the city.
## 4. Music
The music will be done by Vhespir, and it will have a cyberpunk theme, which he specializes in.