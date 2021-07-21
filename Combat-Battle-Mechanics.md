**Attack Process**

* Attack roll 0 to 100, then subtract target’s Evasion
* If attack > 0, attack hits (with base 5 evasion, that means base hit chance is 5%)
* If attack > Crit Threshold, attack crits
  * If crit, damage is increased by a magnitude of `100 / (100 - (Attack Roll - Crit Threshold)) * Crit Bonus`
  * E.g. With an Attack Roll of 75, a Crit Threshold of 40, Crit Bonus of 1.25, and a base damage of 100, the final damage is:
    * Damage = `100 * (100 / (100 - (75 - 40))) * 1.25`
    * Damage = `100 * (100 / 65) * 1.25`
    * Damage = `100 * 1.54 * 1.25`
    * Damage = 192.5
* Skills work the exact same way as attacks, including the ability to crit, evasion affects hit chance, and damage reduction reduces the damage

**Pathfinding Algorithm**
_will post later_