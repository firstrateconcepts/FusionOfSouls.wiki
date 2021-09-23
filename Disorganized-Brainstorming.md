* Each fight gives you a choice of a minion or an item as well as some gold
* Gold income per fight based off of:
  * Base per floor
  * Interest from current gold (probably just follow 1 per 10 max 5 from major autochess games)
  * Bonuses (fight time, meta-progression, etc)
* Elite fights give you a choice of:
  * +1 to "loot level" which increases rarity of post-fight rewards, loot chest rewards, and shop options
  * +1 unit slot (so you can have another unit on the field)
  * +1 item slot (so you can have more items on your hero)
  * +1 Fusion slot (so you can have another fusion)
  * (this is in addition to typical post-battle rewards)
* Boss fights give you all elite rewards as well as a guaranteed rare minion or item
* Normal fights are just minions, but this means they can potentially spawn with class synergies
* At any point you can choose to "fuse" a unit or item into your hero, consuming it and adding a bonus to your character
  * A new passive ability
  * An augment to your active ability
  * One or more base stat increases
* Fusing something into your hero will thus be less powerful overall than keeping it around, but opens up slots for other items/units
* Bosses are heroes that are a fusion of everything you didn't take in post-battle rewards (so every unit and/or item not selected)
  * The boss “escapes” at the end of floor 1 and 2, maintaining whatever fusions it had. The final boss at the end of floor 3 is, thus, a fusion of all units/items you didn’t take the entire run
* Elites are also heroes with fusions, just a small amount of randomly selected fusions (~5?, increasing rarity per floor)
* Your hero starts with a unit cap of 2, an item cap of 1, and a fusion cap of 5
* Units may have one or more classes and each class has a synergy (auto-chess-like)
* Passives added to your character may add stacks of a class which can make your hero count one or more times towards a class synergy, potentially giving you a full class synergy purely from your hero
* Adding a copy of an existing fusion will increase the effect of the fusion
* Active Skill is pure cooldown based, cooldown depended on skill and reduced by cooldown reduction
* Some fusions will have bespoke synergies with other fusions adding even more passives/active augments/base stat increases
* Randomly generated units
  * First rolls rarity
  * Rarity determines # of classes (1, 2, 3, 3 respectively for C/U/R/L)
  * Classes are randomly rolled
  * The first class rolled is the "Primary" class which determines its basic attack
  * Classes determine base stats as well as pool of passives, actives, and stat boosts to pull from
  * Legendary units have 2 passives, one random from C/U/R pools and one random Legendary passive. Legendary units also pull from a different active ability pool that can span classes (e.g. if a Mage + Fighter + Ranger is rolled, could get an ability that synergizes with those class synergies)
    * _[Adrian comment]: Now i really like this idea, and because of that i was thinking what if it’s not only for legendaries, maybe make it so that legendaries are guaranteed a 3 class combo ability ,rares are guaranteed a 2 class ability and uncommons have a chance to have 2, that would mean designing the abilities first then assigning  classes to fit those specific abilities, so if an ability sounds like it could fit 2 classes then make it so it’s a requirement to get the ability. Now, I know this is a lot of additional work, but it is an idea._
  * Rarity also applies a % increase to base stats (0%/50%/100%/150%?)
  * Enemies are rolled the same way. Floor 1 is commons, 2 is uncommons, 3 is rares
  * Example unit:
    * Rolled Uncommon
    * Rolled Fighter first, then Mage
    * Fighter basic attack is just simple melee hit
    * Base stats are rolled. Mage has low Body and Luck but really high Mind, Fighter has good Body and Instinct but low Mind. Uncommon adds 25% increase to all stats
    * Random skill is chosen from Mage and Fighter pool: "Double strike: Attack quickly twice, each attack dealing 125% base damage. Heal for all damage dealt"
    * Random skill augment is chosen from Common/Uncommon pool: "Skill has 25% chance to stun all enemies hit for 1 second"
    * Random passive is chosen from Common/Uncommon pool: "Attacks reduce skill cooldown by 10% of the remaining cooldown"
    * Random base stat increase is chosen from Common/Uncommon pool: "+10% body"
* Reroll tokens. Can be used to reroll merchants or post-battle rewards. Only gained from loot chests, events, and unlocks.
* All heroes have 2 classes
* Heroes gain XP from battles, more from elites & bosses, and level up
  * At a minimum, levelling up increases Primary Attributes
  * Random other thoughts are coming to mind for other bonuses on level-up, whether they be upgrades to that Hero’s skill, new passives, etc
* Instead of "items" being things like equipment (new weapons, armour, etc), items will be "Runes" that you either slot into some Rune holder your hero wears or crush to fuse some of its power into your hero.
* Will want in-game statistics (runs, win-loss, units killed, etc) as well as metrics gathering
  * Metrics gathering will be opt-out but we can prompt users on first opening the game
  * Will need to setup a cloud server to store the metrics
  * Lots of metrics can be gathered, but ultimately looking for metrics to balance around such as win rates with certain heroes, passives, fusion percentages, etc
* Pathing may need to not be STS-like since that makes people angry. Maybe each fight you get 2 options of where to go next, randomly generated?
* I'm starting to think maybe upgrading units has merit, even with the game focused on fusion.
  * ~~3 Units combine into a level 2 unit, gaining 25% increased all primary attributes as well as an extra passive~~
  * ~~3 level 2 Units combine into a level 3 unit, gaining 100% increased all primary attributes as well as a guaranteed legendary passive~~
  * ~~When fusing a level 2 or 3 unit, the newly added passives become available as options, and the base stat increase option is increased by the same factor of the level of the unit~~
  * Units gain XP like heroes do but with no player control over their upgrades.
  * Each level gives the following:
    * More primary attributes (based on class(es))
    * +1 Class Stack of each of the unit's classes
    * Another randomly rolled Fusion option (based on loot level)
* "Relic" System (not called relics so it's not so obvious it's cloned from StS)
  * These are passive bonuses that are more global effects than single-unit passives
  * Examples would be things like "All units gain 1% HP regen", "Loot rolls are lucky", "First reroll of any rerollable option is free", "+1 Gold from battles", etc
  * Guaranteed drop from Elite fights and Bosses in addition to "run upgrades", bosses automatically add a level of rarity to the rarity roll (so bosses can never give Common relics, always Uncommon or better)