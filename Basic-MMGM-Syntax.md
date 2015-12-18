# Basic Syntax

Every functional line of MMGM consists of a **request** and a **value.** The first word in any given line acts as the request, and the rest of the line acts as the value:
```
REQUEST Value goes here
```

## Gamemode Variables

Under the hood, MMGM is simply a means of assigning variables. Nearly every line of a given MMGM file is simply a request to modify a variable in TorqueScript. Using these variables, the gamemode system can logically construct a list of roles.

The most basic function of MMGM is assigning gamemode variables. A gamemode variable can be assigned by simply giving a variable name, followed by its value, in the form of: `<Variable> <Value>`
Some examples:

```
MyVariable Hello world!
SortGroupCt 11
PostSortCall MMTTransformRoles
```

## Prefixes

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

## Temporary Variables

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
//Will set the gamemode variable "Ratio" to the value of the temporary variable "copRatio"
Ratio %%copRatio
```

This operation will replace `%%copRatio` with the current value of the `copRatio` variable. Because this is occurs as the gamemode is _loaded_, and not as it is _processed_, variables automatically handled and modified by the game **will not work as intended when referenced using this operation.** For instance, it is functionally impossible to set a gamemode variable to the current mafia role pot as shown here:
```
//This will not work because mafRoles is modified by the game as the gamemode is processed,
//and the %% operator works as the gamemode is loaded.
//The result will be that CurrentRolePot is assigned to an empty value.
CurrentRolePot %%mafRoles
```

There are a few temporary variables automatically created by the gamemode system which may be useful, and should not be overwritten:
* **members** : Contains the number of players in the current round
* **mafs** : Contains the number of mafia players based on the mafia ratio (`MafRatio`)
* **innos** : Contains the number of innocent (non-mafia) players (determined by the difference of members and mafs)
* **mafRoles** : Contains the current list of mafia roles
* **innoRoles** : Contains the current list of inno (non-mafia) roles
* **maf** : Used as temporary storage for the `isMaf` flag
* **srcNum** : Used as temporary storage for the number of players given by the `RatioVar` gamemode variable
* **ratioRand** : Used as temporary storage for random number results from the `RatioAddRandom` functionality
* **groupMems** : Used as temporary storage for the final number of players in a given sort group
* **rolePot** : Used as temporary storage for roles from a sort group to be added to the final role list
* **ct[ROLEINITIALS]** : Stores the current number of a certain role

**Note that all of these are created and used while processing the gamemode!**

---

## Conditionals

Conditionals are used while processing certain gamemode variables in order to logically determine a boolean (true or false) value. Conditions consist of any number of logical comparisons compared together using "and" or "or."

The logical operations supported in MMGM are:
* **==** : Numerical equality, compares two values to check if they are _numerically_ equal
* **!=**, **<>**, or **=/=** : Numerical inequality, compares two values to check if they are _numerically_ unequal
* **<** : Less than, compares two values to check if the value on the left is less than the value on the right
* **>** : Greater than, compares two values to check if the value on the left is greater than the value on the right
* **<=** or **=<** : Less than or equal to, compares two values to check if the value on the left is less than or equal to the value on the right
* **>=** or **=>** : Greater than or equal to, compares two values to check if the value on the left is greater than or equal to the value on the right
* **$=** : Alphanumeric equality, compares two values to check if they are _alphanumerically_ equal (case-insensitive)
* **=** : General equality, compares two values to check if they are alphanumerically or numerically equal.
* **has** : Used to check if the value on the right is contained within the space-separated list to the left.
* **contains** : Used to check if the string on the right is found within the string to the left (uses striPos, case-insensitive)
* **not** : Put before an operator to _invert_ its result, so that a true result becomes false, and vice-versa.