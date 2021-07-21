**Primary & Secondary attributes**

* Primary attributes are the fundamentals that define the base level of Secondary Attributes
* Secondary Attributes are derived from two Primary Attributes
* Classes only directly impact Primary Attributes and the Secondary Attributes are derived
* Primary Attributes start at 100 each and Secondary Attributes are derived via a formula
* Passives may augment these formulas
  * An example would be “Mind over Matter” which modifies the HP formula to derive more from Mind than Body
* Items, units, fusions, etc may affect one or more Attributes and may be either Primary or Secondary. Affecting a Primary Attribute modifies the base Secondary Attribute whereas affecting a Secondary Attribute modifies the Attribute directly based off of the base Attribute. They may also directly add base stats (e.g. +4 base evasion)
  * E.g. 10% increased Body would increase the base values of HP, Damage, Damage Reduction, Crit Bonus, and Attack Speed, whereas a direct 10% increased HP would affect the HP after the Base has been calculated

**Primary Attributes**

* Body
  * Affects 5 of 9 Secondary Attributes (HP, Base Damage, Defense, Crit Bonus, Attack Speed)
* Mind
  * Affects 5 of 9 Secondary Attributes (HP, Skill Damage Multiplier, Crit Threshold, Attack Speed, Cooldown Reduction)
* Instinct
  * Affects 4 of 9 Secondary Attributes (Base Damage, Skill Damage Multiplier, Evasion, Cooldown Reduction)
* Luck
  * Affects 4 of 9 Secondary Attributes (Defense, Evasion, Crit Threshold, Crit Bonus)

**Secondary Attributes**

* Hit Points
  * Amount of damage that can be taken before death
  * Formula: `Body (x1) + Mind (x0.5)`
  * Base 150 @ Body 100 + Mind 100
* Base Damage
  * Damage on attack before modifiers, base damage of Skills before modifiers
  * Formula: `Body (x0.25) + Instinct (x0.25)`
  * Base 50 @ Body 100 + Mind 100
* Skill Damage Multiplier
  * Multiplier applied to Base Damage for Skills
  * Formula: `sqrt(Mind + Instinct) / 10`
  * Base 1.4x @ Mind 100 + Instinct 100
  * Example:
    * Base damage of 50, SDM of 1.4x, Skill says "Deal 125% base damage to target and stun target if hit"
    * Skill would do 50 * 1.4 * 1.25 = 87.5 damage (rounded up to 88)
* Defense
  * Flat percentage of damage reduction applied to all incoming damage
  * Formula `sqrt(Body (x0.75)) + sqrt(Luck (x1.25))`
  * Base 20% @ Body 100 + Luck 100
  * 28.1% @ Body 200 + Luck 200
* Evasion
  * Reduces enemy attack rolls by a flat amount, decreasing chance to hit and chance to crit
  * Formula: `Instinct (x0.01) + Luck (x0.04)`
  * Base 5 @ Instinct 100 + Luck 100
* Crit Threshold
  * An attack roll must be higher than this number in order to crit. In addition, critical multiplier is increased by a ratio between the attack roll and the Crit Threshold
  * Formula: `100 - (Mind (x0.025) + Luck (x0.075))`
  * Base 90 @ Mind 100 + Luck 100
  * Example: At the base of 90, an attack roll of 100 would give an extra crit multiplier of 100 / (100 - 90) or 1.1x
* Crit Bonus
  * Multiplier to damage from crits. Stacks multiplicatively with Crit Threshold bonus crit
  * Formula: `sqrt((Body * 0.5) + (Luck * 1.5)) / 10`
  * Base 1.4x @ Body 100 + Luck 100
  * 2x @ Body 200 + Luck 200
  * 2.45x @ Body 300 + Luck 300
* Attack Speed
  * Number of Attacks per Second
  * Formula: `(Body (x0.25) + Mind (x0.25)) / 100`
  * Base 0.5 ApS @ Body 100 + Mind 100 (will attack once every 2 seconds)
* Cooldown Reduction
  * Cooldowns are divided by this number
  * Formula: `sqrt((Mind (x0.6) + Instinct (x0.4))) / 10`
  * Base 1x @ Mind 100 + Instinct 100
  * CD / 1.4 @ Mind 200 + Instinct 200
  * CD / 1.7 @ Mind 300 + Instinct 300
  * Example: 10s cooldown @ Mind 150 + Instinct 170
    * CD = `10 / (sqrt((150 * 0.6) + (170 * 0.4)) / 10)`
    * CD = `10 / (sqrt(158) / 10)`
    * CD = `10 / 1.26`
    * CD = 7.94s

Random example with some numbers thrown around for kicks
![Attribute Numbers](https://i.imgur.com/N82zpRS.png)