## Contents

1. [Basics](#PlayerShield)
2. [Shield durability](#ShieldDurability)
3. [Shield break](#ShieldBreak)
4. [Shield restore](#ShieldRestore)
5. [Shield bash](#ShieldBash)

# PlayerShield

The Player's shield faces *opposite* the mouse pointer.  The shield *automatically* blocks attacks

![Player shield orientation](resources/shield-orientation.png)

---

![Player shield block](resources/shield-block.png)

## ShieldDurability

The shield has a durability limit

- Shield durability reduces in proportion to the strength of the projectile deflected
- Shield durability automatically replenishes over time

![Player shield durability reduction](resources/shield-durability-reduction.png)

---

![Player shield durability replenish](resources/shield-durability-regeneration.png)

## ShieldBreak

The shield breaks if the shield durability is reduced to zero

- While the shield is broken, projectiles cannot be blocked
- While the shield is broken, the Player moves faster (for more on Player movement speeds, click [here](PlayerMovement#MovementSpeeds))

![Player shield breaks](resources/shield-break.png)

---

![Player cannot block while the shield is broken](resources/shield-is-broken.png)

---

![Player increase movement speed while the shield is broken](resources/shield-is-broken-movement.png)

## ShieldRestore

Player shield is restored again once shield durability is completely filled up

![Player shield is restored](resources/shield-return.png)

## ShieldBash

The Player can perform a shield bash attack by launching a charge shot and hitting an enemy with the shield during the blowback.  For more on the charged shot, click [here](PlayerGun#ChargeShot)

![Player shield hits an enemy](resources/shield-bash.png)
