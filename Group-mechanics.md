![](https://github.com/inkoalawetrust/Smart-Marines/blob/main/Wiki/NPC%20groups.png)

This page covers two subjects:
- The marines' interaction with other marines and NPCs and players in general, when they're put in a marine squad group.
- The several ways marines have with which they interact with allies they are incidentally around, such as healing nearby allies.

# Marine squads
Marines can be set up together in custom squads, which allows them to move around and act as a more coherent unit. These squads can also have non-marine members and leaders. Such as being led by other NPCs such as KAI vehicles (See below), players. Or even non-KAI NPCs entirely, though the functionality of that last one is very unsupported. Marines in squads have the following special behaviors:

- [[If the marine leader of group is ordered, all other KAI NPC members will follow.|Taking-orders#groups]]
- Marines in a group follow their squad leader when their order is set to following.
- [[When checking for allies around them, to determine how far they should run away to reload. Marines will check twice as far for fellow squadmates than random nearby allies.|Retreating#allies]]
- [[When alerting allies of a target, marines in a group will alert their squadmates of their target regardless of distance|Alerting allies]]
- When a squad leader dies, the next most powerful NPC or player in the group are picked as the leader.
- [[Marines in groups will comment on an ally in that group dying or being resurrected.|Speaking]]
- Player-led squads, mainly created, by marines [[taking orders]] from said player. Use a group naming scheme that goes like "(Player name)'s X", where X is a unit size name based on how many members the group has, i.e "inkoalawetrust's Platoon"
  - Regiment: 1000+ members
  - Battalion: 300+ members
  - Company: 100+ members
  - Platoon: 30+ members
  - Squad: 8+ members
  - Fireteam: Any member count below 8
  - Group: Generic fallback, this should never really happen.

## Vehicle squads
[[See this section on the MVP documentation.|https://github.com/inkoalawetrust/Military-Vehicles-Pack/wiki/Vehicle-groups]]

## Creating a marine squad
Creating an [[NPC group|https://github.com/inkoalawetrust/KAI/wiki/NPC-groups]] for marines works the same as making any other NPC group. The only difference is that you create an "SM_MarineSquad" class instead. Like this:

`ScriptCall ("KAI_NPCGroup","CreateGroupACS","Meal Team Six",69,420,"SM_MarineGroup");`

For more info on how to use CreateGroupACS(), [[read here|https://github.com/inkoalawetrust/KAI/wiki/KAI_NPCGroup#creategroupacs]]

# General group mechanics

## Healing allies
Marines will heal nearby players and NPCs friendly to them. For more. [[See here|Healing allies]].

## Throwing grenades
When marines throw any grenades offensively, it will cause other nearby marines in a 512 map unit radius around the thrower to wait a few seconds before they throw their own grenade, so marines won't do something like dogpile 20 grenades on a single Imp. However, if the marines' target is really powerful, they will not tell the other marines in the vicinity to wait to throw another grenade. So marines WILL dogpile on something like a Cyberdemon to kill it ASAP.

## Retreating
Marines will retreat less when they have allies near them, for more. [[See here|Retreating#allies]]