_player - player prefab / game object in the game_

_user - the actual person playing the game_

# Overview

For DRY code the player needs to be able to work in both multiplayer and single player, and be able to be a representation of another player and the player the user is controlling.

To achieve this the player is instantiated as an empty shell with only the objects that are synchronised over the network (body and hands). This prefab is only ever spawned inside a wrapper prefab which on start enables all the required scripts and components.

## Single player wrapper

Enables all disabled game objects (such as HUD, pointers, etc) and the following scripts:
* Camera
* SteamVR_Behaviour_Pose    -    tracking of controllers
* TrackedPoseDriver    -    tracking of vr headset
* PlayerVRController    -    sets player height according to vr headset height and aligns camera and more
* Grapple
* UIInteractVR
* LaserPointer
* PlayerRaceController

## Multiplayer wrapper

If the spawned player is not owned by the current user (it's controlled by a different user) then only the `ClientNetworkTransform` components are enabled allowing it to synchronise with the player in the other users game

Otherwise all the components from the single player wrapper are activated as well as the `ClientNetworkTransform` (So that this player is synchronised in other users games)

# PlayerVRController and player offset

The `PlayerVRController` manages the player offset and is implemented to prevent the player being able to walk through walls. It's an object which is spawned in by the controller on start and is a parent to the player with it's origin at (0, 0, 0)

The player offset object is a representation of the users position in the real world. When a user steps 1m forward in real life the player offset is moved 1m forward and the player appears to move 1m forward in the game. This is very important for preventing motion sickness and keeps the player's camera cantered on the players body. Other approaches model the player as being in the centre of the room but this can lead to weird quirks, like the user being able to step outside the players body and view themselves from outside.

Any collisions wrt the player affect the player's position inside the player offset and allow collision to work normally and will push the player away from walls if they try to put their hand through it or walk into them. This doesn't affect the player offset so the player can still move around the room as a way of controlling the player.

**We don't want users to control the player by walking as this is dangerous. The VR has a boundary which warns the player if they are too close to the wall. This is entirely to prevent motion sickness and allows users to explore small areas naturally, without compromising clipping of the player**