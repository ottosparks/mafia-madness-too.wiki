# Adding New Roles
The process of adding new roles to the game is very simple, and allows a lot of room for user creativity. All roles in the game are found in the **Roles Folder**, which is located in **Gamemode_Mafia_Madness_Too/server/roles/**. 

For this documentation, we will be referring to the Custom Role as the Observer. To add this new role into Mafia Madness, simply create a new file in the **Roles Folder** and name it **_observer.cs_**. Then, open _**Main.cs**_, which is also located in the **Roles Folder**, and at the very bottom of the file, add a new line:

`exec("./observer.cs");`

This will ensure that the custom role is loaded into the game. Keep in mind it is imperative that you execute your custom roles _after_ the default ones, as the default roles contain base functions that must be referenced.

***

## Role Object

All roles in Mafia Madness are loaded as script objects, and are constantly referenced by the game code, whether it be displaying the role information in-game or showing corpse information. The role object syntax goes as follows (keep in mind extra values can be added to the object for the sake of custom functions):

    $MM::LoadedRole_Observer = true;

    if(!isObject(MMRole_Observer))
    {
       new scriptObject(MMRole_Observer)
       {
          class = "MMRole";

          name = "Observer";
          displayName = "Observer"; 
          corpseName = "pesky rubberneck";

          letter = "OB";

          colour = "<color:666666>";
          namecolor = "0.4 0.4 0.4";

          canAbduct = false;
          canObserve = true;

          alignment = 3;

          helpText = "\c4You are the <color:66666>Observer\c4. You are able to spectate people.";

          description = "\c4The <color:666666>Observer\c4 is able to observe other people.";
       }
    }


* **$MM::LoadedRole_Observer** - boolean that tells the gamemode whether the role is loaded. In most circumstances, this is set to _true_. _The role will still load regardless of this value._
* **class** - tells the game engine that the object is a member of the _MMRole_ class. Vital for all role-specific functionality.
* **name** - the official name of the role object. This will be processed under all necessary functions.
* **displayName** - the name that is displayed to the client. See _cop_variants.cs_ and _miller.cs_.
* **corpseName** - the job description that is found on the corpse of the role object. 
* **letter** - the role's initial, displayed in the role list. The role's information can be found by using the server command _/des [letter]_.
* **colour** - the color of the role's display name.
* **nameColour** - the color that will be applied to the player name of the respective role.
* **canAbduct** - a custom boolean used to specify whether this role is capable of using the abductor's ability. _Keep in mind that it is optional to include this in the object. If it is not present, the game will automatically set it to false_.
* **canObserve** - another custom boolean, this time used to specify whether this role is capable of using the observer's ability. Since this is the observer role, it will be set to true to ensure that it is able to use the special ability. _Again, keep in mind that this is purely optional, and will be registered as false by default when omitted_. 
* **alignment** - the default alignment of the role. Keep in mind that custom alignments can also be created. The default role alignments go as follows (see _cultist.cs_ for information on how to add custom alignments):
    * 1 - Innocent
    * 2 - Mafia
    * 3 - Neutral (MMT Custom)
    * 4 - Cult (MMT Custom)
* **helpText** - the text that is displayed when the player spawns as their respective role.
* **description** - similar to helpText, this is the text that is displayed when a player types _/des [letter]_ for the respective role.