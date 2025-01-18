#### Editor Path: Marines/AI Marine
#### Class name: SM_Marine
![](https://i.imgur.com/yhKtKH9.png)

THE marine class. This is the primary NPC of the mod. They only have as much health as a player, but wear Green Armor, and make up for it by behaving more intelligently than other monsters, instead of simply being bullet sponges that soak up damage.

This page mainly covers miscellaneous features that aren't major enough to warrant their own pages. But here is an overview of their major abilities:

### Attacks
Of course, marines have a variety of attacks, such as throwing high explosive, frag, and smoke grenades. Firing the rifles at different fire modes, and several melee attacks. They try to intelligently pick whichever attack is the most appropriate for the situation at hand, such as not throwing HE grenades at targets that are highly resilient to explosions, being more likely to throw grenades at groups, and sometimes deciding to melee very weak nearby enemies to death. For more information, check the [[Ranged attacks]] and [[Melee attacks]] pages.

### [[Retreating]]
![](https://github.com/inkoalawetrust/Smart-Marines/blob/main/Wiki/Retreating.png)

Marines can run away from things that endanger them, such as their own grenades, other marines aiming at them (If low on health) (And other KAI hazard zones, such as [MVP attacks](https://github.com/inkoalawetrust/Military-Vehicles-Pack/wiki)), dangerous enemies, run away when they need to reload*, etc. When running away they will also try to avoid obstacles in the way, and will also try to run around corners if available, to take cover from the threat.

*Broadly speaking. It depends on factors like how dangerous their target is, how many allies they have around them and how powerful THEY are, etc.

### [[Dodging]]
![](https://github.com/inkoalawetrust/Smart-Marines/blob/main/Wiki/Dodging.png)

Marines can dodge incoming projectiles if said projectiles will harm them. They can also try to dodge homing projectiles by running away from them, including ducking down when they get too close, to try and throw them off. However they do have less situational awareness of projectiles if the projectile in question is coming from behind them.

When dodging, they will also account for how much space they have, i.e if their left is blocked by a wall, they will dodge to the right instead of jumping into a wall.

### [[Parkour]]
![](https://github.com/inkoalawetrust/Smart-Marines/blob/main/Wiki/Parkour.png)

Marines have way more movement options than normal monsters. In addition to their relative normal movement, they can climb, jump, crouch, and jump down over obstacles. This behavior is completely unscripted, so it doesn't rely on pre-placed nodes (i.e jump here, climb there, etc), or anything of the sort.

### [[Taking cover]]
![](https://github.com/inkoalawetrust/Smart-Marines/blob/main/Wiki/Cover.png)

Marines are able to dynamically take cover from enemies using any part of a level that only partially obstructs their hitbox, including level geometry and attack blocking actors like decorations (As long as the prop isn't too small or breakable and low on health).

When in cover, they'll generally stay behind it until all enemies in sight are dead, their target comes behind their cover, something like a grenade gets too close, or if the cover just generally just vanishes for some reason.

Marines will take cover either behind whatever they happen to be behind, or will also actively look for cover to their left and right to run to.

### [[Group mechanics]]
![](https://github.com/inkoalawetrust/Smart-Marines/blob/main/Wiki/NPC%20groups.png)

Marines can be put together in groups by either being set up in one through ACS. Being dropped by [specific MVP vehicles which form their own groups with them as the leader](https://github.com/inkoalawetrust/Military-Vehicles-Pack/wiki). Or the player ordering them (See below).

If the marine is leading a group of other marines, and the player orders the leading marine to do something (i.e wander around), the order will be passed to all members too, making all the other marines also wander around, if the leader is set to follow the player, the leader will follow you, while the group members follow the leader.

### [[Taking orders]]
![](https://github.com/inkoalawetrust/Smart-Marines/blob/main/Wiki/Ordering.png)

Marines can take orders by having the player go up to them and press use on them (Unless the marine has User_IgnoreOrders). When used, they will cycle between following whoever ordered them to follow (In this case, you), wandering aimlessly, and standing still. These orders are only relevant when the marine is idle. In addition, if the MVP is loaded, the [radio](https://github.com/inkoalawetrust/Military-Vehicles-Pack/wiki/Radio) can also order them.

Also, when a player orders them, they will automatically form a group with the player, with the player as the leader.

### [[Healing allies]]
![](https://github.com/inkoalawetrust/Smart-Marines/blob/main/Wiki/Healing.png)

Idle marines can decide to give stimpacks to wounded nearby allies, both NPCs and players, with the latter taking precedence. They will go for the weakest ally in range to heal. And have a 40 second cooldown between giving stimpacks by default.

### [[Alerting allies]]
When a marine acquires a new target, they will alert every KAI humanoid (Such as other marines) in a range defined by [[User_AlertRange|User variables]] around them, which is 512 map units by default. Making them begin chasing the marines' target as well. Allies that already have a target will not be alerted because they're busy already. In addition, the KAI_Humanoid members of any groups the marine is part of will be alerted too, regardless of range.

### [[Speaking]]
![](https://github.com/inkoalawetrust/Smart-Marines/blob/main/Wiki/Voices.png)

Marines can use [[voice packs|https://github.com/inkoalawetrust/KAI/wiki/Voice-system]] (If one is given to them through [[User_Voice|User-variables#user_voice]]), which allows them to comment on particular events like seeing an enemy, an ally dying nearby, being ordered, etcetera.

### [[Using emplacements]]
![](https://github.com/inkoalawetrust/Smart-Marines/blob/main/Sprites/Emplacements/Machine%20Gun/MTURB2B8.png)

Marines can use the emplacements such as the [[Machine gun]] turrets. They will avoid going to use turrets that another marine is trying to use to prevent dogpiling, and will not try to use already occupied turrets. Their decision to use a turret near them mainly depends on how safe it actually is to use it. So they will not go to a turret with a hazard zone around it (Such as a KAI attack aimed at it), or one peppered with too much dangerous incoming fire currently.

### [[Taunting]]
![](https://github.com/inkoalawetrust/Smart-Marines/blob/main/Wiki/Taunting.png)

When marines kill a very powerful enemy target NPC, such as Cyberdemon, or an enemy player, they (By default) have a 1/4 chance to play a taunt animation and laugh, or play a taunt voice line if available. If they managed to kill their powerful target by meleeing them to death, they will be twice as likely to taunt. If there is still danger around however, they will not risk taunting their dead enemy.

# Miscellaneous features
Features that aren't major enough to warrant their own page.

## Height variation
![](https://github.com/inkoalawetrust/Smart-Marines/blob/main/Wiki/Height%20variation.png)
###### 16 marines with random colors and heights
Marines don't all look exactly the same, they can spawn with slight variations in both height and width (But to a lesser extent). This is primarily a visual effect, so it doesn't affect their actual hitbox for example, but if a spawned marine is sufficiently tall or wide, they'll get an +5 health bonus, this effect stacks too, so marines that are both tall and wide have +10 health compared to normal.

## Fast monsters
When -fastmonsters is enabled or the specific marine is marked as fast.

- Marines will shoot faster bullets (They will move at 219 m/s instead of 186 m/s).
- Will fire twice as frequently.
- They will move slightly faster than normal.
- They will be able to reload and climb obstacles twice as fast.
- They always try to dodge in the opposite direction of where incoming projectiles are heading, instead of having a small chance of jumping _towards_ them by accident.

Their reload and climb speed is also affected by the much more obscure [_SlowMonsters_](https://zdoom.org/wiki/MAPINFO/Skill_definition#SlowMonsters) mode. It also makes them take more time between firing their gun.

## Custom obituaries
Marines have a variety of obituaries that will print when they kill a player, be it by accident or because they're an enemy. That is to say, they have different obituaries for if they shoot you, punt you into orbit, blow you up with a grenade, kill you with a grenades' shrapnel in particular, etc.

## Supported items
Marines have the ability to actually use some of the items that players can, in a similar manner to how they work for players.

### Armor items
Not actually a unique marine feature, since all GZDoom actors can just, wear armor. But marines also have a dedicated [[User_Armor|User variables]] variable to determine what armor to wear right upon spawning.

### Berserk pack
Marines with berserk packs in their inventories will do 4 to 10 times as much melee damage, depending on the melee attack. And are far more likely to actually USE their melee attacks instead of avoiding confrontation.

### Night vision/Light amp goggles
Marines with night vision goggles will gain the effects of the [+SEEINVISIBLE](https://zdoom.org/wiki/Actor_flags#SEEINVISIBLE) flag, allowing them to immediately see shadow actors (i.e a player with a blursphere), and see past things with [+SHADOWBLOCK](https://zdoom.org/wiki/Actor_flags#SHADOWBLOCK), such as smoke screens.

## Using things
If there's no danger nearby. When a marine goes up to a monster usable line like a door or a lift, instead of continuing to walk around, they will stop and wait for the door or lift to finish moving before continuing to move.

## Alias classes
The mod also included the following sub-classes of marines. The only difference between these and the normal marine is what they're equipped with. These are mainly just meant for if you're just spawning marines from the console. Since user variables can't be set through the console.

### SM_Marine_Berserk
A marine equipped with a berserk pack.

### SM_Marine_Infrared
A marine equipped with the Light Amp goggles.

### SM_Marine_Unarmored
A marine with no armor at all, just with 100 HP.

### SM_Marine_BlueArmor
The exact opposite, a marine with blue armor. Is also actually visually colored blue.

### SM_GigaMarine
A much stronger marine. They start with 200 health and 200 blue armor (So like a player who picked up a Megasphere), [[always spawn at the max height and width|https://github.com/inkoalawetrust/Smart-Marines/wiki/Marine#height-variation]], so they also have an extra 10HP on top of that. Have a berserk pack and light amp goggles. Have [+ALWAYSFAST](https://zdoom.org/wiki/Actor_flags#ALWAYSFAST). Have perfect accuracy. And are marked as THREAT_DANGEROUS instead of THREAT_ABOVENORMAL, which other marines are.

## Easter eggs
The mod has about a dozen little easter eggs attached to the marine NPC.