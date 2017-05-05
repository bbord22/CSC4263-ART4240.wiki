### Summary
In general, the idea behind our game is for it to be one that is focused on speed and dexterity. The average level starts on the left side of the screen at a spawn point and ends when the player has reached the end point. The levels are mostly linear with a fastest route possible, but if a mistake is made there exist other slower routes to recover and complete the level. [Enemies](https://github.com/bbord22/CSC4263-ART4240/wiki/characters) act purely as obstacles to traverse, not as killable entities, and will be sprinkled throughout the levels.


### Player Movement
Regarding movement mechanics, the player "slides" around on the ground upon movement direction change with inertia. The player is able to jump off of the ground and change direction in the air. The player is also able to slide along a wall, if the player is grabbing (holding direction towards) the wall while moving; this slows the player's fall. The player is also able to jump away from the wall that they are sliding on. With these movement abilities, our hope is that the player is able to combine them with the grapple hook ability to traverse the level fluidly and comfortably. Movement controls are explained on the [UI and Controls](https://github.com/bbord22/CSC4263-ART4240/wiki/UI-and-Controls) page.


### Bionic Arm
The main mechanic of our game is the player's bionic grappling arm. The arm is used to traverse obstacles. The grapple hook can only hook onto predetermined "anchor points." In order to pull himself to an anchor point using the grappling hook, the player must aim the cursor at the anchor point he would like to be pulled towards. If the hook reaches a certain range before colliding with terrain, it will disengage. If it collides with an anchor point within it's allowed radius, the hook instantaeously connects and latches to the point of collision. Then the player, in a spring-like manner, is pulled to that point of collision. When the grapple is disengaged by the player, on the release of the Left Click button, the hook is released instantaneously.


### Score System
The component that gives feedback to the player is the game's clock. The player's objective is to complete the level in as little time as possible. The time of the player's most recent run is displayed in the score screen as well as the best time ever played. The player can see the score for the run they just played upon beating the level or dying.


### Life System
The player has one life during each level and is shown a Game Over screen upon death. The player has the option to return to the Main Menu or replay the level from the Game Over screen.