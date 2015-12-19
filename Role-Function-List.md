# Role Scripts
The roles in Mafia Madness use scripts to control their unique abilities. It is imperative that you understand the basic syntax and concepts of TorqueScript before scripting custom roles. **When scripting roles with core namespace methods, you MUST add a parent function in order to prevent core code from being overwritten or broken. You also MUST package ALL namespace methods used in the custom role script. Unparented methods will not work properly, and will most likely break core functions of Mafia Madness.** _For more information, check out [Packaging](http://docs.garagegames.com/torque-3d/official/content/documentation/Scripting/Overview/ReferenceGuide.html#package), [Parenting](http://docs.garagegames.com/torque-3d/official/content/documentation/Scripting/Overview/ReferenceGuide.html#parent), and [Methods](http://docs.garagegames.com/torque-3d/official/content/documentation/Scripting/Overview/ReferenceGuide.html#function)._

***

## Function Dump
* **Abductor**
    * **MM_getAbductionPos()** - returns the dumpster location, or dumping ground for abducted bodies.
    * **MMRole::MM_getCanAbduct()** - returns whether the role can abduct. _UNPARENTED_.
    * **GameConnection::MM_canAbduct(%this)** - returns whether the conditions are correct for an abduction. _UNPARENTED_.
    * **Player::MM_Abduct(%this,%mini,%obj)** - handles the abduction of a player. Teleports the player to the dumpster location and kills him. _UNPARENTED_.
    * **MMRole::onTrigger(%this,%mini,%client,%obj,%slot,%val)** - checks if the player is right-clicking. If all conditions are true, then the right clicked target will be successfully abducted. _PARENTED._
    * **MMRole::onCleanup(%this,%mini,%client)** - handles the cleanup of the role. _PARENTED._