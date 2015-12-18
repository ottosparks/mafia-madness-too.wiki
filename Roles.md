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

```$MM::LoadedRole_Doctor = true;

$MM::DocHealRange = 12;

if(!isObject(MMRole_Doctor))
{
    new ScriptObject(MMRole_Doctor)
    {
        class = "MMRole";
        
        name = "Doctor";
        corpseName = "altruistic clinician";
        displayName = "Doctor";
        
        letter = "DC";
        
        colour = "<color:55ffcc>";
        nameColour = "0.33 1.0 0.8";
        
        canAbduct = false;
        canInvestigate = false;
        canImpersonate = false;
        canCommunicate = false;
        canHeal = true;
        
        alignment = 0;
      
        helpText =         "\c4You are also the <color:55ffcc>Doctor\c4! You can right click someone once per night to make them immune to one bullet or abduction." NL 
                           "\c4Your special ability is best used on Innocents with special powers, like the Cop or Fingerprint Expert." NL 
                           "\c4Your ability requires you to get close to your target, so be careful as people may mistake you for an Abductor!" NL 
                           "\c4You will get a message when someone tries to abduct the target. Good luck!";
        
        description =      "\c4The <color:66ffcc>Doctor\c4 can right click someone once per night to make them immune to one bullet and an abduction attempt." NL 
                           "\c4Its special ability is best used on Innocents with special powers, like the Cop or Fingerprint Expert." NL 
                           "\c4The ability requires you to get close to your target, so be careful as people may mistake you for an Abductor!" NL 
                           "\c4The Doctor will get a message when someone tries to abduct the target. Good luck!";
    };
}```

