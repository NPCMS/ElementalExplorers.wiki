_This is heavily tied into netcode and the lobby system which is where most of it's complexity comes from._

# Overview

When players load into the scene a race manager is created which handles communication between the client wrt race status, checkpoint timings and in the future other stuff.

When a race manager is spawned it looks for all objects with the `checkpoint` tag and adds it to the list of checkpoints. It also configures the checkpoints so when they register a collision it can call the race manager. 

When a player reaches a checkpoint it sends a RPC call to the server (through the race manager) which updates that players status for all players.

The race manager can be spawned at any time so the checkpoints aren't always loaded into the scene yet. If there are no checkpoint it adds a callback to onscenechanged to retry adding checkpoints.

![Scene Loop](https://user-images.githubusercontent.com/54442954/222563086-dd138beb-d31c-4b29-88b3-c9ba76e0a603.png)
## HUD interaction

(Assuming players are spawned after the race controller) the player's hud controller attaches creates a reference to itself in the race manager so that when the race state changes a call is made to the player hud, reflecting the change in race state.

## Future Implementations

A lot of the difficulty comes from the race manager and the checkpoints loading in at different times. In the future, while the world is being generated the race manager would be initialised and any checkpoints would be created after it. This would simplify the code significantly because each checkpoint could instead register itself with the manager and the async problems would be entirely removed
