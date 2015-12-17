# Gamemodes

In Mafia Madness, a "gamemode" is a specific set of rules that the game uses to alter gameplay. Most often, gamemodes are simply new rules that tell the game which roles to use in a given round. In the original Mafia Madness gamemode, creators would have to edit the internal code of the add-on in order to add to or in any way alter the function of gameplay. However, in Mafia Madness (too), tools have been provided to make the process of adding and modifying gamemodes simpler through the MMGM (Mafia Madness GameMode) format. This format allows server hosts and content creators to make gamemodes without having to touch TorqueScript.

---

## Form

MMGM (Mafia Madness GameMode) format functions using a collection of variables which outline the "rules" for the gamemode. The game uses these rules to construct a 'role pot' from which the final role list is drawn. Role pots are simply lists of _potential_ roles that may be assigned in the gamemode. Roles are randomly drawn from each role pot and added into a list which is used to create the final list of roles that the player sees during a round.

The final role list is created through sequential rule sets called "sort groups." Every sort group has its _own_ role pot, and roles from this pot are drawn (according to the outlined rules) and added to the final list. Sort groups are always used in their numerical order, starting at zero.

A simplistic sort group may only require three variables:  

```
[SortGroup2_]  
RolePot O  
Ratio %%copRatio  
RatioVar members
```

Whereas a more complicated group could have more:

```
//Make special mafia roles appear.
[SortGroup3_]
Condition %members > 3, and %mafs > 1
isMaf 1
RolePot V G C
RoleCondition_V %mafs >= 3, or ? 0 1 == 1
RoleCondition_C %mafs > 3
Ratio 1
RatioVar mafs
RatioModCount -1
```

Either way, MMGM format is significantly more simplistic, even if less powerful, than explicit code. For most purposes, MMGM should be sufficient to provide the needed behaviour in a gamemode.
