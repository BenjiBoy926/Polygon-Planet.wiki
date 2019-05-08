# Player
## Contents
1. [Movement](#https://github.com/BenjiBoy926/Polygon-Planet/wiki/Player)
2. [Gun](#Gun)
3. [Shield](#Shield)
4. [Health](#Health)

## Summary
The player in Polygon Planet can do three things: 
- Move
- Shoot bullets
- Block with a back shield

Each of these actions is represented in the [table of contents](#Contents). Here's an expansion of the attributes of each action, as well as attributes not included in the list of Player actions

- Movement
	- Slower while shooting
	- Faster while shield is broken
- Gun
	- Basic shot
	- Charge shot
	- Ammo
- Shield
	- Durability
- Health

## Movement

Player movement is lightweight and snappy, allowing movement in all four directions.  Move using ASDF of arrow keys
![Basic movement drawing](resources/basic-movement.png)

The Player moves faster if they aren't shooting, and *much* faster if their shield is broken.  For more information on shooting, click [here](#Gun).  For more information on the shield, click [here](#Shield)

![Movement speed drawing](resources/movement-speeds.png)

## Gun
The Player aims towards the mouse.  Repeatedly click to shoot.

![Player shooting drawing](resources/shooting-drawing.png)

Each shot reduces the Player's ammo
- Ammo replenishes automatically over time while the Player is not shooting
- Ammo replenishes quickly
- Ammo is a minor limitation that incentivizes careful aiming 
- Ammo keeps the door open for carefully designed player-versus-player modes

If you have ever played the video game *Bloodborne* from the *Soulsborne* series by the developer "From Software" you can compare the stamina mechanic in that game to the ammo mechanic in this one

![Player ammo reduces drawing](resources/ammo-reduce-drawing.png)

![Player ammo replenishes drawing](resources/ammo-regenerate-drawing.png)

Hold down the left mouse button to charge up an attack, and release when charged to release a charged shot

- Charge shot takes up more than one ammo
- Charge shot forces the player back away from the shot

Releasing the mouse button early simply fires an ordinary shot. This move also counts as a shield bash in the opposite direction.  For more information on the shield bash, click [here](#Shield)

![Player charge shot drawing](resources/charge-shot.png)

## Shield

The Player's shield faces *opposite* the mouse pointer.  The shield *automatically* blocks attacks

![Player shield orientation](resources/shield-orientation.png)

![Player shield block]()

The shield has a durability limit

- Shield durability reduces in proportion to the strength of the projectile deflected
- Shield durability automatically replenishes over time

![Player shield durability reduction]()

![Player shield durability replenish]()

The shield breaks if the shield durability is reduced to zero

- While shield is broken, projectiles cannot be blocked
- While shield is broken, the Player moves faster (for more on Player movment, click [here](#Movement))

![Player shield breaks]()

![Player cannot block while shield is broken]()

![Player increase movement speed while shield broken]()

Player shield is restored again once shield durability is completely filled up

![Player shield is restored]()

The Player can perform a shield bash attack by launching a charge shot and hitting an enemy with the shield during the blowback

## Health
