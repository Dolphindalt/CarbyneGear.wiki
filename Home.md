# Carbyne Gear

Table of Contents
* [1] History
* [2] Configuration

***
### History

Carbyne Gear is a remake of the Epic Gear plugin coded by [Frodenkvist](https://github.com/Frodenkvist) around 2013. The plugin was created during the golden age of the [Medieval Lords Server](http://medievallords.enjin.com/) which is run by [Crehop](https://github.com/crehop). Over the years the plugin has not been actively updated so [Dolphindalt](https://github.com/Dolphindalt) took control of the plugin with permission from Crehop himself.

As of January 2016 the project has been under development updated old classes and implementing new features. The plan is to have the plugin live on the Medieval Lords Server as soon as possible.
***
### Configuration

GearConfig.yml

Black:
The color of the armor.
    Chestplate: 
    The part of the armor.
        DisplayName:
        The name to be displayed in the gear store.
        Durability:
        Amount of hits it takes to break the armor.
        Lore:
        - '&4Color codes work and you can have multiple -'s'
        Description of the item under the name.
        Enchants:
        - 'protection,6'
        Name and level of the enchant split by a comma. Can be left blank if no enchants desired.
        Hidden: true
        True or false, hides the item from the store so average players cannot see it.
        Cost: 20
        The amount of money item it takes to purchase the item.
        ArmorRating: 2.0
        How strong the armor is. A full set of diamond armor is equal to 8.0 armor rating.
        DefensiveEffect: DAMAGE_RESISTANCE,1.0,100
        Exclusive to chestplates, syntax EFFECT,Chance,Duration. See list of effects below.

Weapons:
Next config section is weapons.
    Sword:
    The type of weapon.
        1.
        The number, you can add more to include more weapons.
            Type: diamond
            What the weapon is made of.
            Special: SummonHealing
            Special ability which you can use when you have enough special charge.
            SpecialCost: 3
            How much the special costs. Shift + Right Click to cast.
            OffensiveEffect: INCREASE_DAMAGE,0.7,50
            Same concept with the defensive effects but effects are offensive. See effects below.

All possible effects:

ABSORPTION, BLINDNESS, CONFUSION, DAMAGE_RESISTANCE, FAST_DIGGING, FIRE_RESISTANCE, HARM
HEAL, HEALTH_BOOST, HUNGER, INCREASE_DAMAGE, INVISIBILITY, JUMP, NIGHT_VISION, POISON,
REGENERATION, SATURATION, SLOW, SLOW_DIGGING, SPEED, WATER_BREATHING, WEAKNESS, WITHER.
