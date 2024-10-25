![](https://github.com/inkoalawetrust/Smart-Marines/blob/main/Wiki/Healing.png)

When marines are wandering around and idling. They can randomly decide to give stimpacks to nearby wounded allies in a 1024MU radius around the marine.
Marines will give a stimpack to the most wounded ally they can find in the area. They will also generally try to avoid healing allies that already have another marine that is going to heal them. After each heal, there is a default 40 second cooldown before they can hand out another stimpack. The cooldown can be controlled with [[User_HealCooldown|User-variables#user_healcooldown]].

Marines can heal any NPC or player friendly to them, but wounded players will always take precedence. Marines cannot heal themselves with their stimpacks.