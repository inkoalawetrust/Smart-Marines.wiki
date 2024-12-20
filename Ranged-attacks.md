The marines have two ranged attacks, their rifle, and their grenades. This article covers how they use both of those attacks in the most appropriate manner possible.

## The rifle
The marines' most common attack, when firing their rifle, marines can also lead their shots, allowing them to hit moving targets more effectively. They will avoid firing their rifle if it would hit any ally (Their bullets can do friendly fire just fine, at least to anything that isn't a fellow friendly marine or MVP vehicle), or if it would generally not actually hit the target, such as if their target is hiding behind a projectile blocking line, an indestructible solid object, or a destructible object that has too much health for the marine to be able to quickly destroy to get to the target hiding behind it.

### Fire modes
Marines fire their rifle in 3 fire modes, single shot, 3 round burst, and full auto. What fire mod they use is mainly determined by how likely they're to hit their target (Or other enemies).

Normally marines determine this by actually firing imaginary shots at enemies and seeing which ones hit, however that can be turned off with [[SM_DumbHitCheck | https://github.com/inkoalawetrust/Smart-Marines/wiki#sm_dumbhitcheck]], and replaced with a simpler check. Either way, this is effectively a smart distance calculation, so generally, they won't fire full auto at say, 4096 map units away simply because they eyeballed it and determined that most of those full auto shots just won't land.

> Note: If you want to, you can actually view the imaginary bullets they fire by setting KAI_DebugHitChance to true in the console.
#### Full auto
Marines will generally fire in full auto if:

- Their target is very powerful (Such as a cyberdemon). This makes them pretty much always fire at full auto at it.
- If the target, and any other enemies are hit by enough successful hypothetical shots to warrant firing full auto.
- They are low on health, this decreases their standard of how accurate they must be to fire at the enemy (Need half the normal imaginary shots to land), making them more likely to fire full auto than normal.

The full auto burst is the most inaccurate of the bunch. And also produces recoil, however, if the marine is firing full auto kneeling down, they'll experience less recoil, and if they're firing lying down or firing behind cover, then they won't be affected by the recoil at all.

##### Firing mid-dodge
Marines will also fire in full auto sometimes when they're dodging a projectile, and continue to do so until they land. This is by far the most inaccurate of the rifle attacks at +50% of the normal full auto spread.

Marines have a random chance of deciding to fire mid-dodge at either their target, or whoever fired the projectile they're dodging. The less health the marine has, the more like they are to decide to fire in mid air. 

#### Burst
Marines will fire a three round burst if:

- They already decided to not fire in full auto. Likely because the full auto burst would miss most of the shots for any enemies.
- At least 2 of the 3 shots in the burst will land at the target. Unlike full auto fire, this check will not count other enemies that aren't the actual target the marine is aiming for. Since unlike full auto, this fire mod and single shot are supposed to not be spray and pray at crowds of enemies.

The 3 round burst has decent accuracy. And is generally used at distances beyond 30-60 meters for human sized targets.

#### Single shot
Marines will fire a single shot if neither full auto nor burst will hit the target or any other enemies. This the most accurate fire mode of the three, with only about 1/3rd of the spread of full auto.

### Reloading
Marines need to reload their rifle after every 30 shots, generally, they will try [[to retreat|Retreating#reloading]] first if danger is in the area, instead of reloading out in the open. They can also reload while behind [[cover|Taking cover]].

If their reloading is interrupted after they threw away their previous magazine, but they're interrupted by something, such as having to dodge, run away, or they got hurt by an attack. Then when they reload again, they will not play the whole reload sequence again and just skip to putting the new magazine in.

When marines are idle, they will reload their rifle if it's at half ammo or less to have more ammo next time they attack something.

Marines can be made to not need to reload by turning on [[User_NoReload|User-variables#user_noreload]].

### Visually aiming up and down
![](https://github.com/inkoalawetrust/Smart-Marines/blob/main/Sprites/Attacks/Range/Aiming/MARFN2N8.png)![](https://github.com/inkoalawetrust/Smart-Marines/blob/main/Sprites/Attacks/Range/Aiming/MARFO2O8.png)![](https://github.com/inkoalawetrust/Smart-Marines/blob/main/Sprites/Attacks/Range/Aiming/MARFV2.png)![](https://github.com/inkoalawetrust/Smart-Marines/blob/main/Sprites/Attacks/Range/Aiming/MARFX2X8.png)![](https://github.com/inkoalawetrust/Smart-Marines/blob/main/Sprites/Attacks/Range/Aiming/MARFR2R8.png)![](https://github.com/inkoalawetrust/Smart-Marines/blob/main/Sprites/Attacks/Range/Aiming/MARFS2S8.png)

When not firing while lying down (See below), marines will actually visually appear to fire aiming up or down, based on what direction they're facing. This included when they're kneeling down.

### Crouch firing
![](https://github.com/inkoalawetrust/Smart-Marines/blob/main/Sprites/Attacks/Range/Aiming/MARFX2X8.png)![](https://github.com/inkoalawetrust/Smart-Marines/blob/main/Sprites/Attacks/Range/Aiming/Lying%20Down/MARFH2H8.png)![](https://github.com/inkoalawetrust/Smart-Marines/blob/main/Sprites/Crouching/MARCA2A8.png)

Marines will sometimes fire while kneeling or lying down, in fact, while they kinda decide to do randomly, their chance of doing so directly scales with how far away their target is. That's because besides adding more visual variety, shooting while kneeling or lying down will also reduce their full auto recoil, and double their accuracy in all fire modes. Marines can also fire while [[crouching|Parkour]], if they need to attack while crouching under an obstacle.

## Grenades
![](https://github.com/inkoalawetrust/Smart-Marines/blob/main/Sprites/Attacks/Range/Throwing%20Grenade/MARFF2F8.png)

## General grenade conditions
Marines will not throw any grenades offensively if their target is over 1024 map units away, or is flying over their heads. Or if the line of fire to said target is bad (Works more less like for the rifle, no allies in the way, nothing that would stop the grenade).

Marines are also more likely to throw grenades based on how resilient their target actually is to their rifles. So if the above conditions are met. And they're firing at something that's highly resilient to their bullets, they'll be a lot more likely to throw a grenade at it instead. When they decide to throw a smoke or stun grenade, they're also more likely to throw it if their target is really slow.

They are ALSO more likely to throw a grenade based on how many enemies would be caught in the blast (And also how powerful those enemies are), for example, if an Imp they're targeting is surrounded by another 20 Imps that'd be caught in a blast, they'll be more likely to throw a grenade at it.
If a more powerful enemy like a Baron of Hell is in the blast zone, they'll be even more likely to throw one.

However, that can be offset based on how many allies would also be caught in the blast, ESPECIALLY players. This doesn't apply to smoke and stun grenades since they're non lethal.

When marines throw any grenades offensively, it will cause other nearby marines in a 512 map unit radius around the thrower to wait a few seconds before they throw their own grenade, so marines won't do something like dogpile 20 grenades on a single Imp. _However_, if the marines' target is really powerful, they will not tell the other marines in the vicinity to wait to throw another grenade. So marines WILL dogpile on something like a Cyberdemon to kill it ASAP.

### General grenade mechanics
The HE and frag grenades have a 3 second fuse timer. However, either grenade will begin to counter down faster if it bumps into the enemy it's being thrown at. Or, if it's being thrown at a powerful enemy such as a Cyberdemon, the grenade will also fuse faster if its' intended victim is just within it's blast radius in general.

Also, if grenades detonate mid-air, they'll display a different airburst graphic, and generally do a large blast than the ground blast. They can also produce unique water explosions if they fell on a liquid surface, these explosions generally do less damage.

### High explosive grenade
![](https://github.com/inkoalawetrust/Smart-Marines/blob/main/Sprites/Projectiles/Grenades/SMGRC0.png)

A high explosive grenade, basically your generic big boom bomb.
#### Conditions
Marines will somewhat randomly throw HE grenades, but are also more biased towards throwing one if their target is very strong, due to its' higher damage out. But if the target is highly resistant or immune to explosion splash damage, they're more likely to throw a frag grenade.

#### Effect
Produces a large explosion with 256 damage and a 256MU radius on the ground. And a 384MU radius if it detonated in the air.

### Fragmentation grenade
![](https://github.com/inkoalawetrust/Smart-Marines/blob/main/Sprites/Projectiles/Grenades/SMGRA0.png)

#### Conditions
Like HE grenades, marine also kinda pick frag grenades randomly. But will also be far more likely to use one if they're throwing a grenade at a target that is very resistant or flat out immune to the HE grenades' pure explosion. So that the shrapnel will do the damage instead. For example, if a marine is throwing a grenade at a Cyberdemon, they will just about always throw a frag grenade, because the Cyberdemon is immune to splash damage, so that the shrapnel will be the one harming the Cyberdemon.

#### Effect
Produces a smaller explosion with 192 damage and a 192MU radius on the ground. And a 256MU radius if it detonated in air. However, unlike the HE grenade, it also produces 360 pieces of hitscan shrapnel, that do 5 damage each and have a range of 512 map units. This hitscan shrapnel is useful as it can harm enemies that are otherwise immune to explosion splash damage.

### Smoke grenade
![](https://github.com/inkoalawetrust/Smart-Marines/blob/main/Sprites/Projectiles/Grenades/SMGRE0.png)

#### Conditions
Marines will sometimes just rarely decide to throw a smoke grenade at an enemy or a crowd, as long as the target is not able to see straight through the smoke. But unlike the other two grenade types, they mostly use smoke grenades when [[retreating|Retreating#smoke-grenades]].

#### Effect
Produces a smoke screen of [+SHADOWBLOCK](https://zdoom.org/wiki/Actor_flags#SHADOWBLOCK) smoke particles, that make enemies trying to fire through them get a serious aim penalty. Making it hard for them to shoot at whatever is in, or on the other side of the smoke.

### Flashbang
![](https://github.com/inkoalawetrust/Smart-Marines/blob/main/Sprites/Projectiles/Grenades/SMGRG0.png)

#### Conditions
Marines will sometimes just randomly decide to throw a flashbang at an enemy or a crowd, as long as the target is not is not a bleeding actor with 1000+ health, or a +NOBLOOD actor (Like a robot) with 200+ health. They are especially fond of using them against otherwise invulnerable enemies like players in god mode, since it's one of their one viable retaliation methods against invincible enemies.

#### Effect
Flashes a very bright yellow light strobe, and painlocks any enemies with 1000 health or less (For +NOBLOOD actors, this is 200 health or less). It also plays a pitched ringing sound that lowers in volume over time ([[And can be turned off entirely | https://github.com/inkoalawetrust/Smart-Marines/wiki#sm_flashbangsound]]), and flashes the players' screen white.