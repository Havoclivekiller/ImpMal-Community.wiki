Welcome to the ImpMal-Community wiki! All these options can be found in the settings of the module. Images show options checked - none of these options are on by default.

# Features
## Party Sheet
![PartySheet1](https://github.com/Havoclivekiller/ImpMal-Community/blob/main/img/PartySheet1.png)

[Check next page!](https://github.com/Havoclivekiller/ImpMal-Community/wiki/Party-Sheet)

## Roll Prompter
![RollPrompt](https://github.com/Havoclivekiller/ImpMal-Community/blob/main/img/rollprompter.png)

Made a roll prompter, so you can make your players make a specific test. You can make all players make the roll or just specific ones, choosing a skill and specialization. You can also add a modifier or SL bonus/penalty.

## Automated Criticals on NPCs
These two options automate adding Criticals into NPCs. If "Show NPC..." isn't checked, the Critical will now show up in the chat but will silently be added to the NPC.

![AutoCrit](https://github.com/Havoclivekiller/ImpMal-Community/blob/main/img/autocrits.png)

## Counter Attack Talent Support (by @Causodes)
This option, when enabled, will insert a button to Opposed chat message, if the defender wins and has the Counter Attack talent. You can either have the button to be always used or to enforce the limit, which is reset during combat rounds.

![CounterAttack1](https://github.com/Havoclivekiller/ImpMal-Community/blob/main/img/counterattack1.png)
![CounterAttack2](https://github.com/Havoclivekiller/ImpMal-Community/blob/main/img/counterattack2.png)

# Changes
## Change Condition/Zone Images
Allows changing of condition, zone and other icons that are in the system. The basic icons were done by me, but you can point to a different folder.

![IconChange](https://github.com/Havoclivekiller/ImpMal-Community/blob/main/img/iconchangecondzone.png) 

![IconChange2](https://github.com/Havoclivekiller/ImpMal-Community/blob/main/img/iconchange2.png)
## Token Movement Measurement
When you drag your token, you can see the relative speeds based on the optional grid movement (swift being 16m). 

![TokenRuler](https://github.com/Havoclivekiller/ImpMal-Community/blob/main/img/tokenRuler.png) 

![TokenRuler2](https://github.com/Havoclivekiller/ImpMal-Community/blob/main/img/tokenruler2.png)

## Delete Initiative Message
This auto deletes initiative messages. It is best used if Alternative Initiative isn't used.

![DeleteInit](https://github.com/Havoclivekiller/ImpMal-Community/blob/main/img/deleteinit.png)

## Shorten Ranges
This uses the ranges from the CRB and changes how they are displayed in ranges.

![Short1](https://github.com/Havoclivekiller/ImpMal-Community/blob/main/img/shortenRange1.png)

![Short2](https://github.com/Havoclivekiller/ImpMal-Community/blob/main/img/shortenRange2.png)

## Zone Tooltip
When you hover over a Region (Zone) and hold the Left Alt (you can configure this), you will see a tooltip show up with information about that Region's Traits and Effects.

![ZoneTooltipImg](https://github.com/Havoclivekiller/ImpMal-Community/blob/main/img/zonetooltip.png)

# Optional
## Shooting into Melee
This adds an input in Ranged attacks for Shooting Into Melee optional rule - for each creature next to target, you get -1 SL. If you fail by the number of -SL from Shooting into Melee, a tag will be added that you hit the wrong target.

![ShootingMelee1](https://github.com/Havoclivekiller/ImpMal-Community/blob/main/img/ShootingIntoMelee1.png)

![ShootingMelee2](https://github.com/Havoclivekiller/ImpMal-Community/blob/main/img/ShootingIntoMelee2.png)

![ShootingMelee3](https://github.com/Havoclivekiller/ImpMal-Community/blob/main/img/ShootingIntoMelee3.png)

## Automate Spread
Spread Trait of weapons can now be automated using these options. This might be removed if it will be added in system itself. Spread has many configurations, thus it has its own settings window. Each should be self-explanatory.

![Spread1](https://github.com/Havoclivekiller/ImpMal-Community/blob/main/img/automatespread1.png)

![Spread2](https://github.com/Havoclivekiller/ImpMal-Community/blob/main/img/automatespread2.png)

## Automate Inflict
Inflict Trait of weapons can now be automated using these options. This might be removed if it will be added in system itself. Three options are here: Enabled will apply Condition to everybody based on the damage/no-damage rules or they can do tests based on Optional Rules in the CRB, the last one can be set that Troop level enemies will not make tests, thus speeding up combat.

![Inflict1](https://github.com/Havoclivekiller/ImpMal-Community/blob/main/img/automateinflict1.png)

![Inflict2](https://github.com/Havoclivekiller/ImpMal-Community/blob/main/img/automateinflict2.png)

# House Rules
## Alternative Initiative
Basic initiative is set by the stats of the character, never changing. Here you can introduce your own initiative formula. Here's the default version `d10 + @combat.initiative + @skills.reflexes.total/100`, which rolls 1d10 and adds the default initiative value, making it varied.

![AltInit](https://github.com/Havoclivekiller/ImpMal-Community/blob/main/img/altinit.png)
## Critical/Fumble on All Tests
Some tests in the book, that are outside of combat, mention Criticals and Fumbles, the system doesn't support this, so here's an option to add Critical/Fumble to all tests.

![CritFumbleTests](https://github.com/Havoclivekiller/ImpMal-Community/blob/main/img/critnoncombat.png)
## Alternative Master Crafted
This reduces the Armour provided by Master Crafted from 2 to 1, except for Power type of armour like Light Power Armour and Power Armour. The reasoning behind this is that Master Crafted makes it easy to: skip upgrades and make wacky combinations with Subtle. Making it +1 instead of +2 allows to have upgrades without the need to be Master Crafted the next step and does not create as wacky of values. It is advised to increase Master Crafted Armour effects that have special effects like Flak Armour grants +1, increase it to +2 on Master Crafted.

![AltMaster](https://github.com/Havoclivekiller/ImpMal-Community/blob/main/img/altmaster.png)

## Boosted Rend
This adds Penetrating to all Rend weapons equal to 1/2, rounded down. Penetrating doesn't show up in qualities but should show up in final calculation. The reasoning behind this is that Rend feels like a weak trait that gets beaten, when you compare Mono Sword vs Chainsword. It is always better to deal damage now, instead of next turn.

![BoostRend](https://github.com/Havoclivekiller/ImpMal-Community/blob/main/img/boostrend.png)

## Limit Force Damage
This limits Force Weapon bonus damage to Willpower Bonus of the wielder. Damage still is doubled against Daemon species of enemies. This was done because melee psykers are very powerful and taking Sanctioned Psyker is more for damage than amount of power you can wield. Thus, someone with powers like Iron Limb, 50 Willpower and Sanctioned Psyker could easily get +20 Damage on a single swing.

![forceNerf](https://github.com/Havoclivekiller/ImpMal-Community/blob/main/img/forceNerf.png)

## Additional Ranges
If you use many Zones and want some weapons to go beyond Extreme. You can use this option. Setting it to 0 will remove additional ranges.

![BeyondRanges1](https://github.com/Havoclivekiller/ImpMal-Community/blob/main/img/additionalranges1.png)

![BeyondRanges2](https://github.com/Havoclivekiller/ImpMal-Community/blob/main/img/additionalranges2.png)



# Not Implemented House Rules
## Change to Master Crafted & Shoddy
This won't be implemented as it would be a mess. 

![MasterShoddy](https://github.com/Havoclivekiller/ImpMal-Community/blob/main/img/House%20Rule%20Master%20Crafted%20and%20Shoddy%20Items.png)

## Shoddy Armour
Per rules, Shoddy armour should have its Armour reduced by 2, the system doesn't take account to it. When it does, I will implement this part of the house rule.

![ShoddyArmour](https://github.com/Havoclivekiller/ImpMal-Community/blob/main/img/House%20Rule%20Master%20Crafted%20Armour.png)