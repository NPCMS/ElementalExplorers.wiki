# Overview

Multiplayer has been implemented using Netcode for GameObjects (NGO) in conjunction with Unity Gaming Services (UGS) Relay. NGO was chosen over other platforms for a variety of reasons: integration with USG means that no third party cloud providers are required; it supports fast development iteration as it implements functionality by adding component to GameObjects; it was determined production ready as of Sept 20, 2022 making it a cutting edge technology. A drawback to this is that there is currently less support available due to few community debugging postings.

## Network Architecture

Elemental Explorers will use a 2 player Peer-to-peer (P2P) architecture where Player 1 acts as the host to run the game server and Player 2 connects to that player. All communication must be routed through the Relay server to avoid issues with directly connected players needing to setup port forwarding and firewall permissions.

![network architecture diagram](https://github.com/alexelwood14/alexelwood14/blob/main/network-architecture.png?raw=true)

Connection management is adapted from the [Unity Boss Room example](https://github.com/Unity-Technologies/com.unity.multiplayer.samples.coop/tree/v2.0.4) which uses a finite state machine (FSM) to leverage polymorphism to uniquely handle all NetworkManager events depending on the context in which they happen.

## Setup Guide

The Unity Editor should already be connected to the UGS project but if it is not:
1. Open `Edit>Project Settings>Services`
2. Click `New Link...`
3. Click `Use an existing Unity project ID'
4. Under `Organizations` select `NPCMS`
5. Under `Projects` select `ElementalExplorers`
6. Click `Link project ID`

If you are unable to see the Organization NPCMS in step 4 then your Unity ID may not have the correct access. Contact a developer who is a 'Manager' or above in the organisation to check access privileges. 

## Required Packages

- Netcode for GameObjects (Must be version 1.2.0. Older versions are incompatible with our implementation)
- Multiplayer Tools
- Relay
- [ClientNetworkTransform](https://docs-multiplayer.unity3d.com/netcode/current/components/networktransform/index.html#:~:text=that%20is%2C%20interpolation-,ClientNetworkTransform,-%23) (Installed as a GitHub Package)