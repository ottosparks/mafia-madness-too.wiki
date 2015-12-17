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

---

## Basic Syntax

Every functional line of MMGM consists of a **request** and a **value.** The first word in any given line acts as the request, and the rest of the line acts as the value:
```
REQUEST Value goes here
```

Under the hood, MMGM is simply a means of assigning variables. Nearly every line of a given MMGM file is simply a request to modify a variable in TorqueScript. Using these variables, the gamemode system can logically construct a list of roles.

The most basic function of MMGM is assigning gamemode variables. A gamemode variable can be assigned by simply giving a variable name, followed by its value, in the form of: `<Variable> <Value>`
Some examples:

```
MyVariable Hello world!
SortGroupCt 11
PostSortCall MMTTransformRoles
```

### Prefixes

The vast majority of lines in an MMGM file will be gamemode variable assignments. Since many of these variables can have fairly tedious names, such as `SortGroup0_RoleAddRandom`, MMGM provides a method to automatically prefix a set of gamemode variables. This can be done by simply enclosing a word in square brackets ([...]), as shown here:
```
[SortGroup4_]
Condition %mafs > 1, and ? 0 2 > 0
RolePot G
isMaf 1
Ratio 1
RatioVar mafs

//Will equate to:
SortGroup4_Condition %mafs > 1, and ? 0 2 > 0
SortGroup4_RolePot G
SortGroup4_isMaf 1
SortGroup4_Ratio 1
SortGroup4_RatioVar mafs
```

Note that this will only use the _first word_ of whatever is inside the brackets. As such, a prefix assigned as `[put this before stuff]` will only prefix variables with `put`. MMGM also provides a means of prefixing assigned values by enclosing a word in angle brackets (<...>) in the same fashion:

```
<PutBefore>
SomeVariable This

//Will equate to:
SomeVariable PutBeforeThis
```

### Temporary Variables

MMGM also features a means of assigning and accessing temporary variables. Temporary variables can be used to store information such as role ratios, chances, or other values. To assign a temporary variable, you simply add a percent symbol in front of the variable name:

```
%tempVar 0.5
gamemodeVar 50
```

Temporary variables are also affected by prefixes:

```
[PrefixStuff]
%LikeThis please

//Will equate to:
%PrefixStuffLikeThis please
```

Temporary variables may be accessed in MMGM by using two percent symbols in a row, followed by the variable name:

```
//Will set the gamemode variable "Ratio" to the current value of the temporary variable "copRatio"
Ratio %%copRatio
```

This operation will replace `%%copRatio` with the current value of the `copRatio` variable. Because this is occurs as the gamemode is _loaded_, and not as it is _processed_, variables automatically handled and modified by the game **will not work as intended when referenced using this operation.** For instance, it is functionally impossible to set a gamemode variable to the current mafia role pot as shown here:
```
//This will not work because mafRoles is modified by the game as the gamemode is processed, and the %% operator works as the gamemode is loaded. The result will be that CurrentRolePot is assigned to an empty value.
CurrentRolePot %%mafRoles
```

There are a few temporary variables automatically created by the gamemode system which may be useful, and should not be overwritten:
*members : Contains the number of players in the current round
*mafs : Contains the number of mafia players based on the mafia ratio (`MafRatio`)
*innos : Contains the number of innocent (non-mafia) players (determined by the difference of members and mafs)
*mafRoles : Contains the current list of mafia roles
*innoRoles : Contains the current list of inno (non-mafia) roles
*maf : Used as temporary storage for the `isMaf` flag
*srcNum : Used as temporary storage for the number of players given by the `RatioVar` gamemode variable
*ratioRand : Used as temporary storage for random number results from the `RatioAddRandom` functionality
*groupMems : Used as temporary storage for the final number of players in a given sort group
*rolePot : Used as temporary storage for roles from a sort group to be added to the final role list
*ct[ROLEINITIALS] : Stores the current number of a certain role