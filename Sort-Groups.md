Sort groups are at the heart of the MMGM format. They outline the behaviour of the gamemode, telling the game which roles to use, and how to use them. Sort groups are always processed sequentially, beginning at zero, and there is no set limit to how many sort groups a gamemode may contain.

Sort groups are created through gamemode variable array SortGroup[index, variable]:
```
//Always make a fingerprint expert appear with more than three players.
SortGroup1_Condition %members > 3
SortGroup1_RolePot F
SortGroup1_Ratio 1
SortGroup1_RatioVar members
```

However, because it is arduous and repetitive to include the prefix on every line, it is advised to instead use the variable prefixing functionality provided in MMGM in order to simplify reading and modifying files:
```
//Always make a fingerprint expert appear with more than three players.
[SortGroup1_]
Condition %members > 3
RolePot F
Ratio 1
RatioVar members
```

Note that this prefix will remain until changed; if you wish to remove the prefix you may do so by putting no contents within the square brackets:
```
//Remove the current variable prefix
[]
SortGroupCt 11
```

## Role Pots

Sort groups can be thought of as "decks" from which roles are drawn and added to the final "hand" of roles. From that hand, roles are distributed to the players. As such, sort groups **must** have a role pot; a sort group with an empty role pot will simply be skipped during processing. The role pot is just a list of roles that a sort group may add into the final role list, given by the roles' initials:

```
//A role pot containing the miller, amnesiac, and spy roles.
RolePot L AM S
//Role pots can have any number of roles. Some may only have one:
RolePot O
//Some role pots may list roles more than once to increase their chances of being drawn:
RolePot V V V C C D
```

### Mafia vs Inno Pots

An artifact of old Mafia Madness code is the hard distinction between mafia and innocent roles in gamemode sorting. It is necessary to indicate that a sort group is a mafia group through the `isMaf` flag:
```
//Force the game to always make an abductor appear.
[SortGroup0_]
RolePot A
isMaf 1
Ratio 1
RatioVar mafs
ForceMinMembers 1
```

In the background, the purpose of this distinction is to ensure that empty mafia spaces are always filled with a generic mafia role, and empty innocent spaces are always filled with a generic innocent role. This also relates to ensuring that mafia roles always appear first in the role list.