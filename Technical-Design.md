[Home](https://github.com/Calvin-Davidson/Paraphrenia/wiki)

# Introduction

To ensure a proper realization of the product, we designed all our technical systems in advance and documented these designs as a guide for implementation.

# Technical design

The technical design of this game can be split up into a few different parts:
* [Patient player](https://github.com/Calvin-Davidson/Paraphrenia/wiki/Technical-Design#patient-player)
* [Nurse player](https://github.com/Calvin-Davidson/Paraphrenia/wiki/Technical-Design#nurse-player)
* [Ghost](https://github.com/Calvin-Davidson/Paraphrenia/wiki/Technical-Design#ghost)
* [Event scripting](https://github.com/Calvin-Davidson/Paraphrenia/wiki/Technical-Design#event-scripting)
* [Multiplayer system](https://github.com/Calvin-Davidson/Paraphrenia/wiki/Technical-Design#multiplayer-system)
* [Audio systems](https://github.com/Calvin-Davidson/Paraphrenia/wiki/Technical-Design#event-scripting)

## Patient player
The patient player does not have any inherent player movement system. What it does have is a basic camera controller which has limited yaw and pitch inputs, as well as the ability to press certain buttons to have the character nod, shake their head, lean into preset directions, or scream to get the other player's attention.

## Nurse player
The nurse player has basic movement which includes a player and camera controller. The camera has a simple pitch limit. The Nurse also has the ability to pick up the Patient's wheelchair. To simplify development, we simply merge the rigid bodies of the two players during movement. Lastly, the Nurse gets chat input to communicate with the Patient.

## Ghost
The ghost has a simple AI that drives its actions. It walks around the map randomly based on which doors the player opened, it has 3 states, roaming, following, and searching. 

**Roaming:** Walks around the map randomly waiting for the player to get in sight for 1 second. after which it changes to the following state 

**Following:** When in this state it will move to the last position it's seen the player, this makes it so it knows exactly where the player is untill line of sight is broken. When it reaches the last known position and does not see the player it will move to the search state.

**Searching:** This state makes the enemy spin in a random direction, left or right, and look for the player. If the enemy sees the player this way it will go back to following, and if the enemy does not see the player, it will return to roaming after a certain duration.

<img width="396" alt="image" src="https://user-images.githubusercontent.com/53999981/234538534-a6f342ed-db93-4ed9-a66f-6a10bdfddec8.png">
<img width="396" alt="image" src="https://user-images.githubusercontent.com/53999981/234538559-6af92e44-fab0-4901-99e3-e12317d044fc.png">

When testing the enemy, we had to visualize what it can see. We could not simply create a colored pie shape for its line of sight, as it would go through walls. Instead, we had to create a more dynamic solution, with a procedural mesh. This mesh is created through a dedicated algorithm. This algorithm casts rays in a fan-like pattern within the pie slice of the field of view. If there is a long distance between two of the rays, it concludes there must be a mesh corner between those two rays. It casts a few more rays, splitting the area between the initial two rays in half with every iteration, until it finds the mesh corner, and marks it. This way, the procedural mesh can maintain a low poly count while having a high accuracy towards staying true to the shape of what the enemy can actually see.


## Event scripting
We will be building basic systems that allow us to script behavior at a very high level within our level design. One example is our timer script. This script simply alternates between an on and off state, with random minimum and maximum delays between each switch. When switching states, the script calls an UnityEvent that can drive other behavior. This script will be used to randomly open or close doors or to make lights flicker.

A second system will be a volume-based trigger system, that can invoke UnityEvents as well, based on either the Nurse, Patient or both players entering or leaving the volume.

Lastly, all these rudimentary control scripts will be enabled or disabled through a master state manager script. This script will keep track of player progress, and make sure puzzles cannot be skipped / sequence broken.

## Multiplayer system
### The netcode library
For our multiplayer system we decided to go with Unity's netcode as it's from Unity self it's easy to implement. Netcode for gameobjects is Unity's successor for UNet. It's based on the same system but has some quality of life improvement and is easy to write clean and readable code. 

### The transport
Unity netcode has its default transport but as we can't open the network ports at school we decided to use a relay server from Photon. While our development location is blocking connections to the photon server we can work around it using a mobile hotspot.

due to technical limitations in the development environment, we are using 2 transports

**[PhotonTransport](https://github.com/Unity-Technologies/multiplayer-community-contributions)** for networked testing on different networks or the same network.

**NetCodeTransport** is used for testing on 1 device as we don't require an outside connection.

### Player movement/grabbing.
As the nurse player is the only player that's able to move he owns both the Wheelchair and the Nurse object. The wheelchair camera is however owned by the wheelchair player.

Our first approach to grabbing was to simply change the wheelchair parent so it would be a child of the nurse. While this works it brings a lot of issues due to only the server being able to change ownership. This means that when the non-server client tries to pick-up it first has to request the ownership change and then wait for the server to change the ownership. This made the wheelchair feel very unresponsive to the non-server client.

To work around this issue/bug we reworked the Wheelchair.cs script to get the previous rotation and position of the nurse and simply move whenever the nurse moves, the rotation is done using RotateAround so it still rotates around the pivot point. This gives much better results as the nurse-player does not need to request the parenting change.




### Networked components and utils
**NetworkedObjectVisibility**

This script can be used to change visibility or rendering per client, for our game we needed some objects to be only visible to the patient player, which this script can be used for. The script itself does not enable or disable the rendering, you can decide what to do based on visibility by using its events.

<img width="293" alt="image" src="https://user-images.githubusercontent.com/53999981/234530683-0aad230d-5a93-4d9c-8bee-b172eac16c5a.png">



**PlayerOwnershipHandler**

Certain objects should be owned by one player while others should be owned by another, using this script we can decide whether the patient or nurse player owns an object, this can be used for the player objects themself or for objects that should only react to one of the players.

<img width="298" alt="image" src="https://user-images.githubusercontent.com/53999981/234531067-320f8461-b16f-44af-ba82-b2aa0c6fcc3d.png">


**NetworkEvent**

Networked event is a utility class that makes it easier to listen to and call networked events. Rather than doing multiple clientRpcs and serverRpcs to call events you can simply initialize a NetworkedEvent which will internally use UnityEvents, these events will then be called when you invoke the NetworkedEvent.

There also is support for only doing specific actions on the server or only specific actions on the client
Called is invoked on both the server and the client

<img width="301" alt="image" src="https://user-images.githubusercontent.com/53999981/234531872-8824bb34-1dea-4b74-ac8c-3d36f8d5c9dc.png">

#### Latency
For networked games latency is important, The networked event can be called on both the server and client depending on the permission it has.
When invoking a networked event on the server we can directly send the data to all clients where as the client has first send it to the server which can then relay it to all clients. 

This system does not currently support instant callback for the client invoking. If t

<img width="720" alt="image" src="https://github.com/Calvin-Davidson/Paraphrenia/assets/53999981/6159f28c-4cdc-478b-a016-ded3b2b06624.png">

<img width="720" alt="image" src="https://github.com/Calvin-Davidson/Paraphrenia/assets/53999981/eb179a8f-d934-4a63-ac4c-f68db9e64531.png">



**NetworkedSceneLoader**

When networking we sometimes need to change scenes from the start menu to the actual map or from the map to the end screen. Using this utility class we can change the scene using UnityEvents and don't need to manually change in the code itself.

<img width="296" alt="image" src="https://user-images.githubusercontent.com/53999981/234532497-861924d3-1cfc-43db-bcc8-9a56c2e84f38.png">


**NetworkedTriggerVolume**

This class works the same as the TriggerVolume, the only difference is that it's networked and called on every client.

<img width="286" alt="image" src="https://user-images.githubusercontent.com/53999981/234532700-ca491406-513f-4365-88a6-05ae6041504a.png">


**ServerOnlyObject**

This object does not have any settings, the only thing it does is enable or disable the object based on whether you are the server or not.


## Audio systems
Audio is a key aspect of any good horror game. As such, we are designing an audio cue system that will be responsible for selecting the correct audio files to be played at the right times. For example, depending on the speed at which a door is being closed, a different sound effect may be selected to make a door being closed softly sound different from a door being slammed shut. This will be done through a scriptable object, which will have basic logic to pick from among an array of audio clips with different methods.

## Complex objects/entities
Certain objects such as the 2 players and the enemyAI require complex state management, we decided to split the logic into different controllers such as an AnimationController, AudioController, and the CharacterController itself.

The character controller is used for absolute needs such as movement, The AudioController, and AnimationController can read properties from the CharacterController to decide which animation state to change or what sound to play.

<img width="720" alt="image" src="https://github.com/Calvin-Davidson/Paraphrenia/assets/53999981/9c42bf77-506a-4b30-9293-2550a2966d35.png">

## Input
For our game we decided to use the old input system, since we are building a prototype that will only support a keyboard and mouse it will be the easiest and quickest to implement.

If the game is fun to play and would be developed further we recommend changing the input system to unity's new one. As this one supports more devices and allows for more abstract input-connecting.  