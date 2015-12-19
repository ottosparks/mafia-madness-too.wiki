# Role Scripts
The roles in Mafia Madness use scripts to control their unique abilities. It is imperative that you understand the basic syntax and concepts of TorqueScript before scripting custom roles. **When scripting roles with core namespace methods, you MUST add a parent function in order to prevent core code from being overwritten or broken. You also MUST package ALL namespace methods used in the custom role script. Unparented methods will not work properly, and will most likely break core functions of Mafia Madness.** _For more information, check out [Packaging](http://docs.garagegames.com/torque-3d/official/content/documentation/Scripting/Overview/ReferenceGuide.html#package), [Parenting](http://docs.garagegames.com/torque-3d/official/content/documentation/Scripting/Overview/ReferenceGuide.html#parent), and [Methods](http://docs.garagegames.com/torque-3d/official/content/documentation/Scripting/Overview/ReferenceGuide.html#function)._

***

## Contents
The following is a list of content blocks by role letter. Click the letter to navigate to the corresponding block.
* [A Roles](https://github.com/ottosparks/mafia-madness-too/wiki/Role-Function-List#role-dump-a)                    
* [B Roles](https://github.com/ottosparks/mafia-madness-too/wiki/Role-Function-List#role-dump-b)
* [C Roles](https://github.com/ottosparks/mafia-madness-too/wiki/Role-Function-List#role-dump-c)
* [D Roles](https://github.com/ottosparks/mafia-madness-too/wiki/Role-Function-List#role-dump-d)
* [F Roles](https://github.com/ottosparks/mafia-madness-too/wiki/Role-Function-List#role-dump-f)
* [G Roles](https://github.com/ottosparks/mafia-madness-too/wiki/Role-Function-List#role-dump-g)
* [H Roles](https://github.com/ottosparks/mafia-madness-too/wiki/Role-Function-List#role-dump-h)
* [I Roles](https://github.com/ottosparks/mafia-madness-too/wiki/Role-Function-List#role-dump-i)
* [J Roles](https://github.com/ottosparks/mafia-madness-too/wiki/Role-Function-List#role-dump-j)
* [M Roles](https://github.com/ottosparks/mafia-madness-too/wiki/Role-Function-List#role-dump-m)
* [R Roles](https://github.com/ottosparks/mafia-madness-too/wiki/Role-Function-List#role-dump-r)
* [S Roles](https://github.com/ottosparks/mafia-madness-too/wiki/Role-Function-List#role-dump-s)
* [T Roles](https://github.com/ottosparks/mafia-madness-too/wiki/Role-Function-List#role-dump-t)
* [V Roles](https://github.com/ottosparks/mafia-madness-too/wiki/Role-Function-List#role-dump-v)

### Role Dump A
* **Abductor**
    * **MM_getAbductionPos()** - returns the dumpster location, or dumping ground for abducted bodies.
    * **MMRole::MM_getCanAbduct()** - returns whether the role can abduct. _UNPARENTED_.
    * **GameConnection::MM_canAbduct(%this)** - returns whether the conditions are correct for an abduction. _UNPARENTED_.
    * **Player::MM_Abduct(%this,%mini,%obj)** - handles the abduction of a player. Teleports the player to the dumpster location and kills him. _UNPARENTED_.
    * **MMRole::onTrigger(%this,%mini,%client,%obj,%slot,%val)** - checks if the player is right-clicking. If all conditions are true, then the right clicked target will be successfully abducted. _PARENTED._
    * **MMRole::onCleanup(%this,%mini,%client)** - handles the cleanup of the role. _PARENTED._

* **Alarmist**
    * **serverCmdStopRecruit(%this,%a0,%a1,%a2,%a3,%a4,%a5)** - server command used to stop a player from being recruited.
    * **GameConnection::MM_caStopRecruit(%this)** - returns whether the conditions are correct for stopping recruitment. _UNPARENTED_.
    * **MinigameSO::MM_clearCultProtections(%this)** - clears all protections on players when called. _UNPARENTED_.
    * **GameConnection::MM_cultRecruit(%this,%src)** - adds a check for cult protection to the default cult recruitment function. Will break out of recruitment if the client is protected. _PARENTED._
    * **MinigameSO::onDay(%this)** - clears the protection status of players when the new day is loaded. _PARENTED._
    * **MMRole::onCleanup(%this,%mini,%client)** - handles the cleanup of the role. _PARENTED._

* **Amnesiac**
    * **serverCmdTakeRole(%this)** - server command used to take the role of the held body.
    * **GameConnection::MM_isAmnesiac(%this)** - returns whether the conditions are correct for taking roles. _UNPARENTED._
    * **GameConnection::MM_RememberRole(%this,%role)** - handles the taking of roles, as well as the conversion to different alignments. _UNPARENTED._

### Role Dump B
* **Boom Guy**
    * **MMRole_BoomGuy::onTrigger(%this,%mini,%client,%obj,%slot,%val)** - spawns an explosion whenever the boom guy presses their space button. _PARENTED._

* **Bubble Buddy**
    * **GameConnection::MM_canBubble(%this)** - returns whether the conditions are correct for using bubbles. _UNPARENTED._
    * **StaticShape::bubbleIn(%this,%col,%size,%opacity,%time,%steps,%prog)** - handles the expansion of the bubble when it is activated. _UNPARENTED._
    * **StaticShape::fadeOut(%this,%col,%start,%time,%steps,%del,%prog)** - handles the fading of the bubble after it is activated. _UNPARENTED._
    * **Player::MM_ActivateBubble(%this)** - handles the bubble's activation. _UNPARENTED._
    * **MMRole::onAssign(%this,%mini,%client)** - assignment of a bubble buddy into the role system. _PARENTED._
    * **MMRole::onCleanup(%this,%mini,%client)** - handles the cleanup of the role. _PARENTED._
    * **Player::damage(%this,%obj,%pos,%amt,%type)** - adds a check for activating the bubble. If the player is damaged and they are the bubble buddy, their bubble will activate. _PARENTED._
    * **MMRole::onDeath(%this,%mini,%client,%srcObj,%srcClient,%damageType,%loc)** - handles the bubble's fade if the bubble buddy is killed, or kills them when the bubble has deactivated. _PARENTED._