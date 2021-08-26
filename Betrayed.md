## A poor soul, smitten by the Gods from whom you once learned their power. You are now cursed to sustain yourself upon the lifeforce of others in order to survive.

# Powers

## 1. Curse of Madness

**You were sent mad, reducing your ability to comprehend battle beyond simple swords.**
Player cannot use Shields
Player cannot use Ranged Weapons (Bow, Crossbow, Trident)
Player has 4 armour points removed


(no_shield, no_bow, less_armour)

_This stuff is so spread in the code that there could be more but I can't find it/have put it somewhere else -S_

## 2. A Mania for Pain (ia)

**You are tantalised with an inability to consume regular food, having been cursed to receive sustenance from the pain of others.**
The Player cannot eat "normal" food.
The Player can still eat Cake and Poisonous Potatoes.
When the Player kills another entity, they gain 10 Hunger, 10 Saturation, and adds 1 Greg Point.
If the entity is a Creeper, it adds an additional 49 Greg Points (for a total of 50).
When the Player hits another Player, they gain 1 Hunger Point and 1 Saturation Point.
When in the Soul Sand Valley Biome, the Player gets 2 Greg Points per second.


(kill_hunger, player_kill_hunger, soul_sand_valley)

## 3. Extreme Hunger

**You are burdened with an inextinguishable appetite for the souls of others, causing you to lose hunger at a much greater rate.**
The Player has 4x faster Hunger loss.


(extreme_hunger)

## 4. A Silver Lining

**After you liberate 1000 creatures, you are able to release the learned powers of the Pantheon for a short period of time.**
When the Player is at 1000 Greg Points, they can activate Greg Mode (Primary Ability).
Activating Greg Mode will send the message "The beast has released its true form"
When in Greg Mode, the Player:
- Gains Speed III (for 30 ticks)
- Gains Glowing I (for 30 ticks)
- Jump Boost I (for 30 ticks)
- Night Vision I (for 12s ticks)
- Water Breathing I (for 30 ticks)
- Fire Resistance I (for 30 ticks)
- Loses 3 Greg Points per second.
- Gains +18 Attack Damage
- Can see all other nearby entities as though they have Glowing.

When at 0 Greg Points, Greg Mode will deactivate.
Upon Deactivation, it will send the message "The beast has ran out of energy and returned to its original form."


(blood_bar, the_true_beast, bool, the_true_beast_powers, remove_bool,  the_true_beast_remove)

## 5. Dwarven Arms

**You possess the power to mine with your bare fists, which you have learnt from the Dwarven Gods**
Allows the Player to break all blocks in "morgan:all_stone" as though broken with a pickaxe.
Breaks those blocks 5x times faster than as with a normal fist.


(miners_arms, strong_arms_break_speed)

## 6. A Powerful Hunger

**If you fail to fulfil your cursed Hunger, the hidden fury of the Gods will cause you to explode with the death of a Thousand creatures.**
Upon reaching 0 Hunger, you "explode", flinging all nearby players into the air.
This will:
- Playsound particle.soul_escape
- Playsound entity.ghast_hurt
- Playsound entity.axolotl.death
- Playsound entity.blaze.death
- Playsound entity.cat.death
- Playsound entity.creeper.hurt
- Playsound entity.dolphin.death
- Create soul particles above the Player
- Kill the Player


(just_fucking_explode)

# Hidden Powers:

## 1. beast_buffs

The Player gains a hidden +5% (x1.05) Movement Speed
The Player gains a hidden +50% (x1.5) Attack Damage

## 2. hungry_glow

When at 8 Hunger Points or lower, the Player can see all nearby entities, as though they had Glowing.

## 3. double_jump and jump_bool

Allows the Player to take a second jump* mid-air.
Plays Sound particle.soul_escape.
Displays Particle soul at the Player's feet.
*Actually adds 0.75 to the player's upwards y velocity.

"morgan:hungry_glow",
        "morgan:jump_bool",
        "morgan:double_jump",
        "morgan:dash",
        "morgan:happy_villager",
        "morgan:extra_craftings",