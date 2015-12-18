# Roles
In Mafia Madness, "Roles" are special sets of abilities that are uniquely applied to participating players. Each person may get a different role during the game, and it is their job to explore and effectively use their role's special abilities to help their team succeed. There are four alignments, each with their own special roles. The players of each alignment must win by killing every other unaligned role.

***

## Adding New Roles
The process of adding new roles to the game is very simple, and allows a lot of room for user creativity. All roles in the game are found in the **Roles Folder**, which is located in **Gamemode_Mafia_Madness_Too/server/roles/**. 

For this documentation, we will be referring to the Custom Role as the Observer. To add this new role into Mafia Madness, simply create a new file in the **Roles Folder** and name it **_observer.cs_**. Then, open _**Main.cs**_, which is also located in the **Roles Folder**, and at the very bottom of the file, add a new line:

`exec("./observer.cs");`

This will ensure that the custom role is loaded into the game. Keep in mind it is imperative that you execute your custom roles _after_ the default ones, as the default roles contain base functions that must be referenced.

## Role Object

All roles in Mafia Madness are loaded as script objects, and are constantly referenced by the game code, whether it be displaying the role information in-game or showing corpse information. The role object syntax goes as follows (keep in mind extra values can be added to the object for the sake of custom functions):

    $MM::LoadedRole_Observer = true;

    if(!isObject(MMRole_Observer))
    {
       new scriptObject(MMRole_Observer)
       {
          class = "MMRole";

          name = "Observer";                   // the name as handled by the gamemode
          corpseName = "pesky rubberneck";
          displayName = "Observer";            // the name as displayed to the client (see cop variant and miller)

          letter = "OB";

          // role colors. self explanatory 
          colour = "<color:666666>";
          namecolor = "0.4 0.4 0.4";

          // booleans used to say whether this role is able to perform certain actions
          canAbduct = false;
          canCommunicate = false;
          canInvestigate = false;
          canImpersonate = false;
          canObserve = true;                   // this boolean says that the observer is allowed to perform his special ability

          alignment = 3;

          // helpText is displayed when the player spawns.
          helpText = "\c4You are the <color:66666>Observer\c4. You are able to spectate people.";

          // description is displayed when you type /des [letter]
          description = "\c4The <color:666666>Observer\c4 is able to observe other people.";

      

