![](https://github.com/inkoalawetrust/Smart-Marines/blob/main/Wiki/Voices.png)

[[If one is given to them through User_Voice.|User-variables#user_voice]] Marines can use KAI voice packs to speak out loud on events occurring at or around them.

# Speech types
Events that marines will comment on, and what KAI voice type they use to do so.

## Seeing enemies
Marines use the "See" voice type whenever they see an enemy NPC or player. If the pack has a "PlayerSee" type defined, they will use that when seeing players specifically.

## Wandering around
Marines that are aimlessly wandering around will use the "Idle" voice type randomly.

## An ally nearby or in a [[group|Group-mechanics]] has died or been resurrected
Marines will comment on allies within a 512MU radius of them (Or allies they share a group with) dying, or being resurrected. When an ally dies, they use the "AllyDeath" voice type, when an ally is resurrected again, they use the "AllyRevive" voice type.

If the pack has an "AllyPlayerDeath" type defined, they will use that type in place of the generic one when a player ally is killed.

> [!TIP]
> Commenting on an ally in a group dying or reviving only works with groups not marked with NPCGRP_NOMEMBERALERT.

## Being scared of really dangerous enemies
When marines are scared off by a really dangerous enemy and run away from them (i.e too close to a Cyberdemon or enemy player with god mode), hey will utter their "Fear" voice type.

If the pack has an "PlayerFear" type defined, they will use that type in place of the generic one.

## [[Running from hazards|Retreating#hazards]]
Marines will shout one of their "Hazard" voice type lines when running away from any KAI hazard they are in range of.

## [[Being given orders|Taking-orders]]
Marines will say the "OrderChange" voice type when their order is changed by anything.

## Joining an NPC group
Marines will say the "GroupJoin" voice type when they enter an NPC group. This voice type will take precedence over them speaking when simply being bossed around.

# Custom speech types
Marines also have some custom voice types that they use.

## Incoming grenade
Marines will sometimes use the "Grenade" voice type in place of the generic "Hazard" type when [[running from a grenade in particular|Retreating#grenades]].

## Entering [[emplacements|Using-emplacements]]
Marines will utter the "TurretIn" voice type when they enter any KAI emplacement, such as the [[Machine gun]].

# Setting up your own voice packs
For information on writing custom voice packs [[check here|https://github.com/inkoalawetrust/KAI/wiki/Voice-system#kai_voices]]. This page already lists both the built-in and custom voice types the marines use. If you don't have voice lines for a particular type or just don't want them, you can simply not add them in your custom voice. Once done, you can set the marines' [[User_Voice|User-variables#user_voice]] to the name of your pack, and they will begin speaking in that pack.

Below is the default HECU voice pack that they have, as reference:
```
Voice HECU
{
	See = "HECU/Sight1", "HECU/Sight2", "HECU/Sight3", "HECU/Sight4", "HECU/Sight5", "HECU/Sight6", "HECU/Sight7"
	Idle = "HECU/Idle1", "HECU/Idle2", "HECU/Idle3", "HECU/Idle4", "HECU/Idle5", "HECU/Idle6", "HECU/Idle7"
	AllyDeath = "HECU/DeadAlly1", "HECU/DeadAlly2", "HECU/DeadAlly3", "HECU/DeadAlly4", "HECU/DeadAlly5", "HECU/DeadAlly6", "HECU/DeadAlly7"
	Fear = "HECU/Fear1", "HECU/Fear2", "HECU/Fear3", "HECU/Fear4"
	Hazard = "HECU/Hazard1", "HECU/Hazard2", "HECU/Hazard3", "HECU/Hazard4", "HECU/Hazard5"
	OrderChange = "HECU/Order1", "HECU/Order2"
	GroupJoin = "HECU/GroupIn1", "HECU/GroupIn2"
	Custom Taunt = "HECU/Taunt1", "HECU/Taunt2", "HECU/Taunt3"
	Custom Grenade = "HECU/Grenade"
	Custom TurretIn = "HECU/TurretIn"
	Custom Heal = "HECU/Heal1", "HECU/Heal2"
}
```
