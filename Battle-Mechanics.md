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

- Go column by column, starting with column closest to center
  - Check if any unit in attack range and start attacking
  - If no current target set, check if any unit in aggro range and set as target
    - If target set by this, movement will transition from "move forward" to "move towards target". Aggro range now disabled until target dies
    - If no unit found in aggro range, increase aggro range radius by 1 grid square
  - Get next movement square
    - If has target, movement square will be next open square "towards" target. This may produce imperfect pathfinding which is ok for now
    - Otherwise, next is "one forward"
      - This follows the pattern of checking for open squares based on this decision tree:
        - X towards enemy side, no Y
        - XY towards enemy side
        - Y only, no X
        - XY backwards
        - X backwards only, no X
        - XY movement favors moving towards the middle of the arena over moving towards the edges
    - A square is "open" if the following are true:
      - A non-moving unit is not currently located in that square
      - A moving unit has not already targeted that square for its next movement
      - A unit moving diagonally will not intersect our diagonal movement
  - Initiate movement
    - For now, let's just make this a moveTo and all this inside a fixed updater. We'll smooth it out later

"Towards" Target pathfinding:

* Get current Manhattan Distance
* Follow "forward" pattern on open tiles
  * If adjacent to, that's a good target so go now
* Repeat once, removing the previous node from consideration
  - If no valid tile found, reset path and go back to 2, filtering out the attempted tile
  - If all valid tiles have a longer Manhattan Distance than from the previous tile, reset path and go back to 2, filtering out the attempted tile
  - Otherwise, the path has at least 2 valid steps
* Return the "Next" node NB: Target can become "blocked" and we need to handle it