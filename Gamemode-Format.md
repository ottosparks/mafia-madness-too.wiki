# Gamemode Format

Mafia Madness (too) features a simplified method of creating gamemodes using a special text file format.
This format allows content creators to make gamemodes without having to touch TorqueScript.

## Form

MMGM (Mafia Madness GameMode) format functions by setting a collection of variables which outline the "rules" for the gamemode. The game uses these rules to construct a 'role pot' from which the final role list is drawn.

The final role pot is created through sequential rule sets called "sort groups." Every sort group has its _own_ role pot, and roles from this pot are drawn (according to the outlined rules) and added to the final pot.