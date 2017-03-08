### Summary
In general, the idea behind our game is for it to be one that is focused on speed and dexterity. The average level will start on the left side of the screen at a spawn point and will end when the player has reached the end point. Multiple path options will be available to the player with some being more obvious. Enemies will act as a nuisance and minor point contributor and will be sprinkled throughout the levels.

### Player Movement
Regarding movement mechanics, the player will "slide" around on the ground upon movement direction change with inertia. The player will be able to jump off of the ground and will be able to change direction in the air. The player will also slide along a wall if he/she is touching the wall while moving; this will slow the player's movement along the wall. The player will also be able to jump away from a wall that they are sliding on. With these movement abilities our hope is that the player will be able to combine them with the grapple hook ability to traverse the level fluidly and comfortably.

### Bionic Arm
The main mechanic of our game is the player's bionic grappling arm. The arm is primarily used to traverse obstacles. In order to pull him/herself to a location using the grappling hook, the player must fire the hook at the desired terrain to be pulled to. If the hook reaches a certain range before colliding with terrain, it will be pulled back to the player's arm. If it collides with terrain within it's allowed radius, the hook will connect and latch to the point of collision. Then the player will be be pulled in a straight line vector to that point of collision at which point the hook will release and return to the player's arm. If the hook hits an enemy that is not the heavy enemy type, the enemy will be killed. If the enemy hit is a heavy enemy, their shield will be pulled away. This will make them vulnerable to a hook if hit and they will be killed like the other enemy types.

### Score System
The main component that will give feedback to the player will be the built in score system. Player score will be determined by two factors. The first is the amount of time that it took the player to traverse the level and complete it. This will be converted into a numerical score and added to the second factor, which is the amount of enemies killed while traversing the level. With score being a function of time taken and enemies killed, our game should be able to accurately judge the performance of the player and give them clear points to improve on in order to improve their score.

### Life System
Our game will have a life system in order to prevent the player from having infinite tries to complete the level. Three lives will be given to the player at the beginning of the game and lives will be given to the player at certain checkpoints in certain levels. One life is lost upon death. Upon dying with no lives left, the Game Over screen will be presented to the player.

