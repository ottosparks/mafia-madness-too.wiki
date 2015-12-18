Mafia Madness (too) is designed in such a way that most modifications _should not require users to modify their GameMode_Mafia_Madness_Too ZIP file._ Currently, this is made possible primarily through the use of the **LOADCS** request in MMGM. The LOADCS command allows gamemodes to load a TorqueScript file as the server is loading in order to load all required roles, functionality, or other code which does not exist in the base mod.

The LOADCS request will load the given script in the same directory as the MMGM file. The format of the request is: `LOADCS [script name]`

An example of the LOADCS command can be found in the base mmtoo.mmgm file. The gamemode file loads the TorqueScript file mmtoo.cs which contains the function used to add joke roles.

From mmtoo.mmgm:
```
MMGAMEMODE Mafia Madness (too)

//Description:
///\c3Mafia Madness (too) \c4: Standard
///\c4By \c3ottosparks
///\c4Standard gamemode for Mafia Madness Too, includes most newly added roles and a more randomised sorting method.

//Load required scripts
LOADCS mmtoo.cs
...
PostSortCall MMTTransformRoles
```

From mmtoo.cs:
```
function MMGameMode_MMTTransformRoles(%this)
{
	if($MM::DisableMMTJokeRoles)
		return;

	if($MMGctC > 0 && $MMGbringTheLaw && getRandom() < $MMGlawChance)
	{
		$MMGctC--;
		$MMGctLAW++;
	}

	if($MMGjohnCena > 0)
		for(%i = 0; %i < $MMGjohnCena; %i++)
			if(getRandom() < $MMGjohnCenaChance)
				$MMGctJOHNCENA++;

	if($MMGhonkHonk && $MMGctJ > 0 && getRandom() < $MMGhonkHonkChance)
	{
		$MMGctJ--;
		$MMGctCLOWN++;
	}
}
```

This is also an example of another MMGM feature, **Pre-sort** and **post-sort** functions. By defining the gamemode variables `PreSortCall` or `PostSortCall`, a function may be specified to be called before or after the role list is constructed. This behaves similarly to `commandToServer` and `commandToClient` in that the function names are automatically prefixed with `MMGameMode_` when called. This is done as a security measure.

The only argument passed to the function is the Mafia Madness (too) MinigameSO object.