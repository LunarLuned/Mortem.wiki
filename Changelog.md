# This is the mod's entire changelog, every single thing it adds to the game of Minecraft with it's many many mixins and java class files. 

A lovely adventure to follow while this page grows.

## Changelog (Vanilla to Current Mortem [1.0.0])

    - Zombies can infect mobs, chance to infect lowers with defense from armor, can be cured similarly to Zombie Villagers
     
    - Cobwebs aren't as slow walking through, breaking after a certain amount of time
     
    - Weakness amplifies damage you take  
       * Weakness does not apply from fire in The Nether
     
    - Fire applies Weakness in stacking amounts depending on how long you're in the fire (3s = Weak 1, 10s = Weak 2, 20s = Weak 3)
       - Fire damage doesn't activate I frames and works off a separate cooldown
       - Fire spreads much faster now
     
    - Trying to eat food while taking damage cancels action
       * Being on fire does not cancel item usage

    - End Crystals can only be placed on bedrock,  breakable with pickaxes only
     
    * Creaking now does 10 damage (previously 3..?)   

    - Warden buffs
       - Damage the Warden can take is capped to 20 (10 hearts)
       - Warden's armor is increased to 15
     
    - Wither buffs
       - Wither new Dash attack, applies Stagnated on hit & stuns shields
       - Wither Skulls get a buff when the Wither is at half health
       - Wither hearts have a more readable texture now
       - Damage the wither can take is capped to 20 (10 hearts)
       - Wither's armor is increased to 10
       * Wither now should hover closer to the ground
       * Wither has a slamdown attack with buildup
     
     - Ender Dragon's receivable damage is capped to 35 (17.5 hearts), Health is increased to 300 (prev 200), Armor to 20 (prev 0), and explosion proof (bed bombing etc) 
     
     - TNT activates on right click
       - 1 Charcoal and 1 Sand makes 2 gunpowder
       - TNT crafting is now only 4 gunpowder and 4 sand makes 2 TNT
      
     * Copper and Gold tools can now harvest Gold (previously, gold could not harvest itself)

     - Iron Ore is replaced with Hardened Iron Ore.
      - Blowing up Hardened Iron Ore will weaken it to normal Iron Ore; allowing the iron to be mined with a stone pickaxe. 
      - when broken with a stone pickaxe, it only gives you 1-4 iron nuggets
      - with a Copper Pickaxe, you get 3-6 nuggets per block
      - Iron Pickaxe (and better) gives you raw iron.
     
     * Mineshaft Base, an underground structure with a good amount of iron; teaching you how to use TNT against it.

     *  Ruined Portal and Shipwreck Treasure loot tweaked
 
     - When hitting Endermen in a boat, the boat will break and the Enderman will teleport.
       - Endermen now have 4 armor points, previously 0.
       - Endermen stun shields (5s)
       - Endermen aggro other endermen nearby when stared or hit at
     
     - Iron Golems have a 32.5% chance to drop 1-5 iron nuggets
        - Iron Golems can be healed from Iron Nuggets (1 heart), iron ingots (20 hearts)
        - Iron Golems can spawn more longer
        - Iron Golems health is halved to 50, but has 15 armor
     
     - Tools and Weapons with enchantments will not break, rather just stop working at <= 3 durability.
       - Mending is unobtainable
     
     * Fireproof and Floating Item tags.
      * Blaze Rods, Blaze Powder, Nether Star, Magma Cream and Ghast Tears nolonger burn
      * Nether Star and Dragon Egg now floats in the air when in item form.

     * Trident recipe

     - Natural regeneration is nerfed
     
     - Stagnated is a potion effect that lessens the natural regeneration, by increments of 5% per level. Regeneration 2 can cancel out Stagnated at the cost of half of it's duration when applied.
     
     - Campfires can burn logs incredibly fast for charcoal return, and give regen to players who are within 4 blocks of a burning campfire. 
         - Campfires burn out if uncovered while rain starts.
         - Campfires set you on fire and spread fire nearby
         - Campfires do not start lit, can be lit with torches, sticks or flint and steel.
     
     - Stone Copper Ore drops are nerfed while deepslate retains the same drop rate
     
     - Surface Structure loot tables are nerfed in their valuables to balance with the changes implemented
       - End city max-enchanted diamond armor always generates with Curse of Vanishing 
     
     - Anvil has semi-rework where experience cost nolonger scales and experience cost only applies when an item is enchanted, otherwise 'free' on XP cost
       - Anvils can be repaired with Iron Ingots by one state
     
    - Resin clumps work as a 'repair-all' material that fixes metal-based items (copper, chain, iron, gold, diamond)
     
    - While flying with an elytra you will take double damage (projectiles, crashing etc)
       * Elytras can be closed willingly by shifting
       * Elyras will be closed by force by being hit with arrows
       * Elytra Firework usage has higher cooldown (60s)
       * Damage while flying with Elytra capped to 20 HP
     
    - 40% of Villages will spawn abandoned.
    
    * Saw Table (previously called Stonecutter)
      * Crafts Wood and Stone blocks
      * Does damage when in the collision box
      * Slows down the entity when in collision box
      * The more Saws youre touching, the more damage is dealt at once (removes I-Frames while being sawed)
      * Omni-directional block (can be placed on walls and ceiling)


    - Packed and Blue Ice melts in the Nether
     
    - Fungal Infection effect similar to zombification may occur if prolonged (15 mins or more at a time) exposure in fungal nether biomes, can be cured with Immunity and/or Elixirs.
       * Fungal Infection now speeds up when at half health instead of immediate infection     
       * Leaving Nether cures Fungal Infection if above half duration of initial infection

    - Shield nerfs
      - Blocking a hit with shields has a 50% chance to drain 2 hunger (1 stick), and a 10% chance to stun the shield for 1 second 
       - Explosions stun shields (5s)
     
    - Added some drops to farm animals to assist early game
       - Chickens will also drop their feathers occasionally as well as their eggs, working off the same loot table
       - Pigs can drop leather as well (considering leather is also made with pig skin!)
     
    - Ores nolonger get blown up by TNT, making blast mining much more viable.
       - Basalt, Smooth Basalt and Tuff all now have high blast resistance, making them good for lining up TNT (in regards of blast-mining)
       - Explosion Proof Blocks tag
       - Stone blast resistance has been lowered to make blast mining more feasible
     
     - Trident Enchantments have major buffs
       - Impaling now increases damage based off of if the attacker or the victim are in water or rain
       - If both parties are in the water, the damage is increased with a changed calculation
       - Tridents with Loyalty now return if thrown into the void
     - New Trident Enchantment: Ricochet
       - Ricochet will fling itself up to 4 times around the mob the trident hits and nearby mobs. If there are no nearby mobs, it will simply land like normal (Incompatible with Impaling)

     - More items are now repairable
       - bow & crossbow repairs with string
       - trident repair with prismarine and crystals
       - flint and steel repair with iron nuggets
       - shears repair with iron nuggets
       - shield repairs with iron

     * Compasses and Maps now show Coordinates and the direction you're facing while in your main or off hand.
   
     * Durability shows up on items now

     * Players who are invisible's names are redacted when killing someone

     * Protection replaced with Physical Protection (now only protects damage that isnt other Protections, like projectile, blast, fire, fall damage)
        * Physical Protection ench table weight lowered (15 to 5) closer to Projectile Protection weight (which was increased from 5 to 7)     

     * Three new advancements (Thats My Jam! and A Farmer's Delight, Mass Outbreak)

      - Infection potions using a mundane or thick potion with rotten flesh
         - Immunity potions can be brewed off of curing an infection potion with a golden apple in the brewing stand (Extended with Enchanted Golden Apple)
         - Immunity effect damages Zombies, killing them quickly
           * Potions of Rot can be brewed off of Infection Potions and a Wither Rose
     
     - Elixirs are new consumable, made with a milk bucket, honey bottle, charcoal and each elixir's special ingredient. The base elixirs work as a one time item that removes a chunk of potion effects at a time. There are Enhanced variants that give an eight minute immunity to the effects that they remove.
       - Elixir of Poison - removes poison, wither, hunger, nausea, mining fatigue, infected, fungally infected (grants Regen 1 for 10s, extra recipe item is a fermented spider eye)
       - Elixir of Misfortune - removes darkness, levitation, infested, oozing, slow falling, weaving, wind charged (grants Resistance 1 for 10s, extra recipe item is a glowstone)
       - Enhanced Elixir of Misfortune also provides Luck, which has been reworked*
       - Elixir of Vitalization - removes slowness, weakness, nausea, hunger, blindness, mining fatigue (grants absorption 1 for 30s, extra recipe item is a ghast tear)
       - Enhanced Elixir of Vitalization also increases the player's I-Frames
     
    - Copper rails implemented; a very cheap alternative to normal rails (now renamed Iron Rails).
       - Copper Rails can be powered to push minecarts, slightly slower than powered rails and do not increase speed as fast.
       - Copper Rails when unpowered does not slow down the minecart
     
    - Major hostile mob changes
       - Main nightly hostile mobs (skeleton, spider, creeper, zombie) have had their detection range increased
       - Zombies attack animals and crops for healing
       - Creepers continue-ignite distance is lowered to 4 (previously **7**)
       - Creepers do not stop walking when they become ignited
       - Creepers do not take explosion damage
       * Creeper walks slightly faster
       - Skeletons can spawn with or without bows (30% chance)
       - Skeletons, when killed by Wither; effect or skull, will turn to a Wither Skeleton.
       - Spiders do not take fall damage
       - Spiders have a 33% chance to place down cobwebs on hit
       - Spiders can leap towards the player with webs
       - Slimes Spawn naturally
       - Endermen have a 33% chance to teleport the victim on hit (on Normal or Hard)
     
     * Happy Ghasts fly faster when a player is on them. 
       * The speed gradually decreases the more players is on
        * 1 Player on --> 0.085 (35% increase)
        * 2 Players on --> 0.070 (30% increase)
        * 3 Players on --> 0.065 (15% increase)
        * 4 Players / 0 Players on --> 0.05 (0% increase)


    - Potions stack to 8
   
    * Magma Blocks, when touching water; turns to Netherrack
    
    * Crying Obsidian and Magma Blocks have fluid conversions now
    * Crying Obsidian, when touching lava and water; turns to obsidian
     
    - Hunger punishment system
       - 8 hunger (4 bars) you get an attribute of slowness applied to you, half of what Slowness I would normally be
       - 4 hunger (2 bars) you get Stagnated I
       - 3 hunger (1 1/2 bars) the attribute from before is doubled, equalling what Slowness I would normally be
       - 2 hunger (1 bar) you get Stagnated II
       - Like vanilla, at no hunger you take damage
     
    * Farming major revamp
       * Hoe harvesting function with right click
       * Breaking crops without a hoe has a chance to flatten the farmland
       * Harvesting enchantment, has a chance to give 2x loot from crops, goes up to V (15% per chance, up to 75%); incompatible with Chining
       * Chining enchantment, harvests more crops around the crop you harvest at and goes up to III; incompatible with Harvesting.
       * Sugar cane and cactus can be bone mealed
       * Mycelium and Podzol are now tillable, with a bonus starting moisture (around six or seven)
       * Bone meal "bone meals" nearby crops as well
       * Zombies will target farmland and eat it, can regain health from crops
       * Farmland now only breaks if you fall from above 2 blocks onto them.
       * Mobs who just bred are not tempted until theyre able to breed again
       * Hoes have a greater chance to drop seeds on grass break than your fists now.
         * Wooden Hoes have a 30% chance
         * Stone Hoes have a 55% chance
         * Iron Hoes have a 60% chance
         * Copper Hoes have a 65% chance
         * Golden Hoes have a 95% chance
         * Diamond Hoes have a 75% chance
         * Netherite Hoes have a 80% chance
    
    * new block called the Sifting Table
      * Throw natural blocks ontop of it to gain extra loot from when you'd otherwise break it
        * Example being gravel giving flint, it now guarantees to get flint or types of metal nuggets
      * 2 recipes so far
     
    * ~45-50 new food items with way too many to write in one message, and the more effort it takes to get said food, the better it is (similar to how golden carrots are technically the best food due to the cost of it)
       * Cake, Apple Pie and Pumpkin Pie can be shift-right-click'ed to get individual slices