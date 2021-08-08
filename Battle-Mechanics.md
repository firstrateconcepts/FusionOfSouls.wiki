**Attack Process**

* Attack roll 0 to 100, then subtract target’s Evasion
* If attack > 0, attack hits (with base 5 evasion, that means base hit chance is 95%)
* Roll multiplier is determined against Crit Threshold and will be applied to final damage
  * Formula is `100 / (100 - (Attack Roll - Crit Threshold))`
  * This means by default, a roll of 1 against a Crit Threshold of 90 will make the attack do roughly 48% less damage. The closer to the Crit Threshold the attack roll is, the closer to "normal damage" the attack will do
  * This is to give attacks some level of variance and remove some predictability from fights
* If attack > Crit Threshold, attack crits
  * If crit, the attacker's Crit Bonus will be multiplied onto the Roll Multiplier
* Skills work the exact same way as attacks, including the ability to crit, evasion affects hit chance, and damage reduction reduces the damage

Full Example:
* E.g. With an Attack Roll of 75, a Crit Threshold of 40, Crit Bonus of 1.25, and a base damage of 100, the final damage is:
  * Damage = `100 * (100 / (100 - (75 - 40))) * 1.25`
  * Damage = `100 * (100 / 65) * 1.25`
  * Damage = `100 * 1.54 * 1.25`
  * Damage = 192.5

**Pathfinding Algorithm**
_will post later_