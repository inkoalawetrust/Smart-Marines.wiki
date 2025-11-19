Certain behaviors on the marines can be customized or turned off entirely using user variables. This page is a list of all marine user variables and what they do.

### User_Color
The color of the marine, the marines have the following available colors (Case insensitive): Red, Gray, White, Black, Blue, Yellow, Orange, Pink, DarkGreen, DarkRed. And 2 special color types, Default ([No color translation](https://zdoom.org/wiki/Translation)), and Random (Picks one of the aforementioned colors, including just keeping the marine the standard green).
### User_Armor
By default, marines wear the vanilla [GreenArmor](https://zdoom.org/wiki/Classes:GreenArmor). But this variable can be used to give them a different armor item class upon spawning, such as giving them [BlueArmor](https://zdoom.org/wiki/Classes:BlueArmor) instead, or any custom armor item class you might want them to wear. If the user variable is set as a single space, or set to "None" or "Nothing", the marine will spawn unarmored.
### User_IgnoreOrders
If true, the marine will not be able to be ordered around by players that press use on them, even if you're a friend of the marine. Can be useful for situations such as scripted events where they aren't supposed to be listening to you, even if on the same side as you.
### User_NoWeaponDrop
If true, the marine will never drop [[their rifle|The rifle]] when killed.
### User_NoParkour
If true, the marine will not be able to climb, jump and crouch. And instead be mainly restricted to moving like a normal monster.
### User_HealCooldown
How long it takes for the marine to be able to heal an ally again, after they have already healed someone. This is in SECONDS, not tics! Default is 40 seconds between heals. Setting this to -1 turns off healing.
### User_NoCover
If on, marines will never take cover from enemies when on the offensive.
### User_AlertRange
How far around the marine, in map units, will other KAI humanoids be alerted of a target that the marine just acquired. Members of marine squads/groups and general [https://github.com/inkoalawetrust/KAI/wiki/NPC-groups NPC groups] will be alerted regardless of distance. Default is 512 map units. If set to -1, alerting is turned off entirely, even for member of groups the marine is in.
### User_GrenadeThreshold
How likely the marine is to throw a grenade of any kind, except for throwing smoke screens to retreat. The lower it is the higher the chance, setting it higher will increase how dangerous a target and the enemies around it have to be for the marine to toss one. If set to -1, grenade throwing is turned off entirely.
### User_RetreatFactor
A rough multiplier for how far marines run away from danger to reload. The higher it is the more they run away, the lower it is the less they run away, and a value of 0 or less makes them never retreat to reload. Default is 1.
### User_TurretDelay
How long, in tics, it'll take for the marine to try entering another KAI emplacement (Such as the [[machine gun]]) after exiting it. Default is 280 tics (8 seconds). If set to -1, marines will never use emplacements.
### User_TauntChance
How likely the marine is to taunt a powerful NPC or player after killing them, from 0 to 255, default is 64. If they killed them with a melee attack, they'll be twice as likely than the normal taunt chance, to do a taunt. i.e normally there's a 1/4 chance to taunt, but it becomes 1/2 if they killed their powerful victim with melee.
### User_NoReload
Prevents marines from needing to reload by making firing their rifles not spend magazine ammo.
### User_AllyClip
Makes marines able to phase straight through NPCs and players friendly to them.
### User_DodgeRange
The range, in map units. In which a projectile has to be within the marine for them to consider if they should dodge it or not. Setting this to -1 turns off dodging entirely.
### User_Voice
[[The KAI voice pack that the marines look for when wanting to comment on a specific event.|Speaking]] The marines already come with an "HECU" voice pack that you can use to make them sound like HECU infantry from Half-Life 1. Otherwise, you could include a mod pack with a custom [[KAI_VOICES|https://github.com/inkoalawetrust/KAI/wiki/Voice-system#kai_voices]] lump that defines another voice pack to put here.