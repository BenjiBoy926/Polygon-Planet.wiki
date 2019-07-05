## EnemyPhases

All enemies will switch back and forth between two phases - the attack phase and the defense phase:

![Enemy phase diagram](resources/enemy-phase-diagram.png)

During the defense phase, the enemy attacks very little if at all, but takes less damage from attacks.  During the attack phase, the enemy attacks frequently, but takes more damage from attacks.

![Enemy phase images](resources/enemy-phase-images.png)

It's up to the player to decide how they want to approach each enemy phase:

1. Safe play - the player slowly chips away at the enemy's health, then focuses on dodging and blocking while the enemy is attacking
2. Risk play - the player conserves ammo while waiting for the attack phase, then unleashes a volley on the enemy's exposed weak points

### Safe play:
![Safe strategy](resources/safe-strategy.png)
---
### Risk play:
![Risk strategy](resources/risk-strategy.png)

The player can use either of these approaches or any mixture of the two approaches

## Weaknesses

When an enemy has exposed weaknesses during the attack phase, those weaknesses should be along the line of sight to emphasize high-risk high-reward enemy design

![Enemy weakness placement](resources/enemy-weakness-placement.png)