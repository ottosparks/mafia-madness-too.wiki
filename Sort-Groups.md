**Sort groups** are at the heart of the MMGM format. They outline the behaviour of the gamemode, telling the game which roles to use, and how to use them. Sort groups are always processed sequentially, beginning at zero, and there is no set limit to how many sort groups a gamemode may contain.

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

Sort groups can be thought of as "decks" from which roles are drawn and added to the final "hand" of roles. From that hand, roles are distributed to the players. As such, sort groups **must** have a **role pot**; a sort group with an empty role pot will simply be skipped during processing. The **role pot** is just a list of roles that a sort group may add into the final role list, given by the roles' initials:

```
//A role pot containing the miller, amnesiac, and spy roles.
RolePot L AM S
//Role pots can have any number of roles. Some may only have one:
RolePot O
//Some role pots may list roles more than once to increase their chances of being drawn:
RolePot V V V C C D
```

### Mafia vs Inno in MMGM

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

An additional result of this distinction is the existence of the general mafia gamemode variables:
* **MafRatio** : The ratio of mafia to innocents; standard MM value is 0.285714 (2 mafia for every 7 innocents)
* **MinMaf** : Minimum number of mafia in the game
* **MaxMaf** : Maximum number of mafia in the game

## Ratio

The potential size of a sort group, that is, the number of roles it will attempt to draw, is defined by two variables: `Ratio` and `RatioVar`. The ratio variable is a temporary variable name containing a numerical value which is multiplied by the ratio value in order to find the final size of the group, expressed by the formula `RatioVar * Ratio = Size`.

Some examples of ratios:
```
[SortGroup6_]
RolePot L AM S
Ratio %%miscRatio (0.142857, 1/7)
RatioVar members
//With seven members, the size of this group would be one.
//With fourteen members, it would have a size of two.
//members * miscRatio = size
//7 * (1 / 7) = 1
//14 * (1 / 7) = 2
```

```
[SortGroup1_]
Condition %members > 3
RolePot F
Ratio 1
RatioVar members
//This will force a fingerprint expert to be put into the final role list.
//The size of the group is always equal to the number of players.
//Because the fingerprint expert can only be drawn once, the sort group only adds one role.
//members * 1 = size
//5 * 1 = 5
//20 * 1 = 20
```

```
[SortGroup10_]
RolePot AL
Ratio %%miscRatio (0.142857, 1/7)
RatioVar innos
//This group is designed so that the alarmist will only appear with more than seven innocents.
//The size of the group is always below one until seven innocent slots exist, and so no role is added.
//innos * miscRatio = size
//5 * (1 / 7) = 0.71428 (rounds down to zero)
//15 * (1 / 7) = 2.14285 (rounds down to two, but only one alarmist is in the pot)
```