# PlayerShield

The Player's shield faces *opposite* the mouse pointer.  The shield *automatically* blocks attacks

![Player shield orientation](resources/shield-orientation.png)

![Player shield block]()

## ShieldDurability

The shield has a durability limit

- Shield durability reduces in proportion to the strength of the projectile deflected
- Shield durability automatically replenishes over time

![Player shield durability reduction]()

![Player shield durability replenish]()

## ShieldBreak

The shield breaks if the shield durability is reduced to zero

- While the shield is broken, projectiles cannot be blocked
- While the shield is broken, the Player moves faster (for more on Player movement speeds, click [here](PlayerMovement#MovementSpeeds))

![Player shield breaks]()

![Player cannot block while the shield is broken]()

![Player increase movement speed while the shield is broken]()

## ShieldRestore

Player shield is restored again once shield durability is completely filled up

![Player shield is restored]()

## ShieldBash

The Player can perform a shield bash attack by launching a charge shot and hitting an enemy with the shield during the blowback
