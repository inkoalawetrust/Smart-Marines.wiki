#### Editor Path: Marines/Marine Restriction Zone
#### Class name: SM_ActionRestrictor


The mod comes with a special zone actor that can restrict what kinds of actions marines can perform, such as prevent marines in the area from being able to take cover.

![](https://github.com/inkoalawetrust/Smart-Marines/blob/main/Wiki/Action%20Restrictor.png)
###### The action restrictor as it appears in UDB.

# Custom arguments:
![](https://github.com/inkoalawetrust/Smart-Marines/blob/main/Wiki/Action%20Restrictor%20Arguments.png)
###### The action restrictors' arguments in UDB.
The action restrictor uses the following custom arguments:

## Range
The range in which marines have to be to be affected by the restrictor (In map units). A range of -1 affects all marines in the sector the zone is in instead, regardless of how far the marines are from the restrictor. While positive values are a circular range around the zone that a marine must be in to be affected.
## Don't take cover
Marines will not attempt to take cover.
## Don't climb
Marines will not climb over obstacles.
## Don't jump
Marines will not jump over obstacles.
## Don't crouch
Marines will not crouch under obstacles.

# User variables
Since custom arguments only have 5 fields, the rest of the actions that can be restricted by the zone are behind user variables.
## User_NoDodging
Marines will not dodge incoming attacks.
## User_NoHeal
Marines will never heal nearby allies.
## User_DontWarn
Marines will not alert friendly KAI humanoids like other marines of the target they switched to.
## User_NoReloadRun
Marines will not retreat at all to reload. No matter how dangerous their target is.
## User_NoEmplacements
Marines will not use KAI emplacements.
## User_NoSmokescreens
Marines will not throw smoke grenades before retreating to reload.
## User_CheckSight
Special variable. If this enabled, marines in range of the restrictor will ALSO need to have a line of sight to said restrictor for the latter to block whatever actions it is set to block.