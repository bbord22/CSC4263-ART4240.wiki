## Protagonist/Player
### Subject T  
Subject T is the playable character. He has basic movement capabilities: running, jumping, and wall jumping, in addition to a bionic arm that acts as a grapple hook. Movement controls are described on the [UI and Controls](https://github.com/bbord22/CSC4263-ART4240/wiki/UI-and-Controls) page. When faced with an enemy, Subject T has no attacks so his only choice is to out maneuver them. If the player comes in contact with an enemy, the player dies and has to start the level over. Combat and the life system are explained in more depth on the [Gameplay](https://github.com/bbord22/CSC4263-ART4240/wiki/gameplay) page.


## Enemies (Automated Defenses)
### Dasher  
The Dasher is a simple enemy type. He walks back and forth until the player character enters an aggro range. Then, he aggressively moves towards the player. If contact is made between the player and the Dasher, the player will die. The Dasher has one ability besides walking, which is dashing. A dash is an attack/movement ability that adds a force to the enemy in the direction that it is facing. When a walking Dasher comes into contact with a wall or cliff edge, it will about face and begin its walk cycle in the opposite direction.


### Shooter 
The Shooter is also a simple enemy type. It moves back and forth until the player enters an aggro range. Once the player is within the right location, the Shooter stops. If contact is made between the player and the Shooter, the player will die. If the player crosses the aggro threshold, the Shooter will begin to attack. The Shooter has one ability besides walking, which is shooting. The Shooter fires several projectiles towards the player’s current position. If the player comes into contact with one of the projectiles, the player will die. When a Shooter has a walk cycle and it comes into contact with a wall or cliff edge, it will about face and begin its walk cycle in the opposite direction. 