Debug channels are used to add debug information to the log file so we can better troubleshoot issues. You can turn on and off the debug channels in the HUD:

The first 10 channels correspond the drive modes.
Then, for each mode and situation, we have additional channels, for example, if something is wrong with finding a path in Mode 2,
we would need channel 2 for Mode 2 and channel 11 activated for the pathfinder.
We might ask you for other Channels that doesn't seem to make much sence to you, but sometimes, some hidden Informations gets revealed.

- Debugchannel 1 = Mode1 - grain transport
- Debugchannel 2 = Mode2 - unload combine
- Debugchannel 3 = Mode3 - overloader
- Debugchannel 4 = Mode4 - fertilizing and seeding
- Debugchannel 5 = Mode5 - transport
- Debugchannel 6 = Mode6 - fieldwork
- Debugchannel 7 = Mode7 - bale collecto- Debugchannel 8 = Mode8 - field supply
- Debugchannel 9 = Mode9 - shovel fill/empty
- Debugchannel 10 = Mode10 - bunker silo compacter
- Debugchannel 11 = pathfinder
- Debugchannel 12 = triggers
- Debugchannel 13 = reverse driving
- Debugchannel 14 = turns
- Debugchannel 15 = pure pursuit controller
- Debugchannel 16 = load and unload tippers
- Debugchannel 17 = traffic collision/proximity
- Debugchannel 18 = hud action
- Debugchannel 19 = course save/load/generation
- Debugchannel 20 = multiplayer
- Debugchannel 21 = implements
- Debugchannel 22 = other
- Debugchannel 23 = AIDriver common
- Debugchannel 24 = activate cyclic prints --this is to prevent spamming the log if not necessary (e.g. raycasts)