# Enemy
## Contents
1. [Attack Phase](https://github.com/BenjiBoy926/Polygon-Planet/wiki/EnemyAttackPhase)
2. [Defense Phase](https://github.com/BenjiBoy926/Polygon-Planet/wiki/EnemyDefensePhase)
3. [Compound Enemies](https://github.com/BenjiBoy926/Polygon-Planet/wiki/CompoundEnemies)
4. [Enemy examples](https://github.com/BenjiBoy926/Polygon-Planet/wiki/EnemyExamples)

## Synopsis
It is outside the scope of this document to give a complete catalogue of every single enemy that will appear in the game.  Instead, the purpose of the enemy wiki will be to lay down general design rules that all enemies need to obey so that the final project is fun and engaging

## EnemyPhases

All enemies will switch back and forth between two phases - the attack phase and the defense phase:

![Enemy phase diagram](resources/enemy-phase-diagram.png)

During the defense phase, the enemy attacks very little if at all, but takes less damage from attacks.  During the attack phase, the enemy attacks frequently, but takes more damage from attacks.

![Enemy phase images](resources/enemy-phase-images.png)

It's up to the player to decide how they want to approach each enemy phase:

1. Safe play - the player slowly chips away at the enemy's health, then focuses on dodging and blocking while the enemy is attacking
2. Risk play - the player conserves ammo while waiting for the attack phase, then unleashes a volley on the enemy's weak points

### Safe play:
![Safe strategy](resources/safe-strategy.png)
---
### Risk play:
![Risk strategy](resources/risk-strategy.png)

The player can use either of these approaches to fighting or any mixture of the two approaches
