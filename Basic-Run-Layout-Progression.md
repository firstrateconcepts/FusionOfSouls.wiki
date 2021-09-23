Run start:
* Choose a hero
  * Each hero has a different auto-attack, base stats, and active ability
  * Basic concept start with Warrior, Ranger, Mage, unlock more via meta-progression
* Choose 1 of 3 random units
  * These will always be “common” rarity initially
* Choose 1 of 3 random runes
  * These will always be “common” rarity initially

Typical roguelite layout:
* 3 floors
* 10 rooms per floor + boss fight
* Boss is a combination of a random fusion from each unchosen unit/rune from post-battle rewards
* Floors contain:
  * Regular fights
    * Scaling # of enemies and % enemy strength throughout run
  * Elite fights
    * Fewer (usually 1) enemy, but very strong
    * Contains 5 random Fusions
    * Rarity of Fusions based on floor (1 - Common, 2 - Uncommon, 3 - Rare)
    * Guarantees 
  * Shops
  * Loot Chests
  * Events

Post Battle:
* Dialog pops up with the following:
  * Total gold income
  * Unit/Rune selection
  * Hero XP gain
  * Run Upgrade (If elite or boss)
  * "Next room" Button
* Total Gold just animates gold into your gold on the top bar
  * 1 Gold / floor
  * 1 Gold per enemy killed (2x on elite fight, 5x for boss fight)
  * 1 Gold if no unit died
    * May be unbalanced in favor of hero-only runs
  * 1 Gold / 10 gold saved including the gold calculated up until this point
* Unit/Rune selection opens a new dialog (can be rerolled)
  * 2 Squares, one unit one rune. Clicking one closes the dialog
  * 2 Buttons, one for hero one for boss
* Hero XP gain pops up XP bar animation
  * If level up, briefly shows attribute upgrade, then shows level up dialog
    * Level up dialog has 2 options from that hero's current level "pool" of upgrades at that level (can be rerolled)
    * _(Runt idea): I want to make this a skill tree in the future and each hero has its own skill tree_
* Run Upgrade pops up dialog with (3?) upgrade options (can be rerolled)
  * On elite fights, player must select one. On boss fights, player can take all (or as many as they want)
  * Options are (randomly?) selected from the following pool:
    * +1 Loot level
    * +1 Unit cap
    * +1 Rune cap
    * +1 Life
    * +(1-3) Fusion cap
    * +(#) Reroll tokens
      * ~~Scaled based on rarity,~~ maybe like 2-6?
    * ~~+(?%) Hero XP Gain~~
      * ~~Scaled based on rarity roll, something like 25%-100%~~
      * This should be a relic instead
    * ~~+(#?) Flat gold income~~
      * ~~Scaled based on rarity roll, something like 1-4~~
      * This should be a relic instead
    * ~~+1 Room Selection (Rare, maybe too OP to drop from elites)~~
      * This should be a relic instead
    * ~~+1 (things?) dropped from Loot chests (Probably Legendary?)~~
      * This should be a relic instead
    * ~~+1 Run Upgrade options from Elites & Bosses (Rare or Legendary)~~
      * This should be a relic instead
* Next Room button shows dialog with (#) Room options (base 2, increased via meta-progression and run upgrades) (can be rerolled)
  * Rooms are (weighted + randomly) selected from the following list:
    * Normal battle (tooltip shows units) (incredibly high weight to show up at least 1 per selection, medium weight 2 per, low weight 3+ per)
    * Elite battle (tooltip shows units) (clamped to 1-3 per floor)
    * Shop
      * Contains 6 units/runes, 4 run upgrades, and ability to sell units/runes (can be rerolled)
    * Loot chest (Could contain anything, units, runes, run upgrades, straight up raw fusions, or just pure gold) (CANNOT be rerolled)
    * Random Event (Probably one of the last systems to be implemented, this one is painful)
    * "Deal with the Devil" type mechanic (will need to come up with ideas for this)
    * "Blood" Shop? (Can spend lives for stuff)