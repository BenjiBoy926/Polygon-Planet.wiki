## Contents

# CompoundEnemies

A compound enemy has a single main body with any number of destructible parts attached to it

![Compound enemy](resources/compound-enemy-summary.png)

The main body and each of its destructible parts function *exactly* like standalone enemies.  They have their own attack-defense phases, and their own pool of health.  The attack-defense phases of each piece need not happen all at the same time.  In fact, it's more interesting if they happen at different times.

![Compound enemy continued](resources/compound-enemy-phases-and-health.png)

When damage is dealt to a single destructible part, the damage carries over to the health on the main body.  When a destructible part is destroyed, the main body takes extra damage

![Compound enemy health](resources/compound-enemy-health.png)

---

![Compound enemy part destroyed](resources/compound-enemy-part-destroyed.png)

The main body also takes damage from direct shots

![Compound enemy main body damaged](resources/compound-enemy-main-body-hit.png)

The compound enemy is defeated once the main body's health is reduced to zero.  All destructible parts are destroyed when the enemy is defeated.  
