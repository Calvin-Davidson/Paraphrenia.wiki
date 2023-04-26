[Home](https://github.com/Calvin-Davidson/Paraphrenia/wiki)

# Introduction

To ensure a proper realisation of the product, we designed all our technical systems in advance, and document these designs as a guide for implementation.

# Technical design

The technical design of this game can be split up in a few different parts:
* [Patient player](https://github.com/Calvin-Davidson/Paraphrenia/wiki/Technical-Design#patient-player)
* [Nurse player](https://github.com/Calvin-Davidson/Paraphrenia/wiki/Technical-Design#nurse-player)
* [Ghost](https://github.com/Calvin-Davidson/Paraphrenia/wiki/Technical-Design#ghost)
* [Event scripting](https://github.com/Calvin-Davidson/Paraphrenia/wiki/Technical-Design#event-scripting)
* [Multiplayer system](https://github.com/Calvin-Davidson/Paraphrenia/wiki/Technical-Design#multiplayer-system)
* [Audio systems](https://github.com/Calvin-Davidson/Paraphrenia/wiki/Technical-Design#event-scripting)

## Patient player
The patient player does not have any inherent player movement system. What it does have is a basic camera controller which has limited yaw and pitch inputs, as well as the ability to press certain buttons to have the character nod, shake their head, lean into preset directions, or scream to get the other player's attention.

## Nurse player
The nurse player has basic movement which includes a player and camera controller. The camera has a simple pitch limit. The Nurse also has the ability to pick up the Patient's wheel chair. To simplify development, we simply merge the rigidbodies of the two players during movement. Lastly, the Nurse gets chat input to communicate with the Patient.

## Ghost
The ghost has a simple AI that drives its actions. It walks around the map randomly based on which doors the player opened, it has 3 states, roaming, following and searching. 

**Roaming:** Walks around the map randomly waiting for the player to get in sight for 1 second. after which it changes to the following state 

**Following:** When in this state it will move to the last position it's seen the player, this makes it so it knows exactly where the player is till he breaks line of sight. When it reaches the last know positions and does not see the player it will move to searching state.

**Searching:** This state makes the enemy spin in a random direction, left or right and looks for the player if the player is no longer around the enemy and not within sight it will switch back to the Roaming state.

<img width="396" alt="image" src="https://user-images.githubusercontent.com/53999981/234538534-a6f342ed-db93-4ed9-a66f-6a10bdfddec8.png">
<img width="396" alt="image" src="https://user-images.githubusercontent.com/53999981/234538559-6af92e44-fab0-4901-99e3-e12317d044fc.png">


## Event scripting
We will be building basic systems that allows us to script behavior at a very high level within our level design. One example is our timer script. This script simply alternates between an on and off state, with random minimum and maximum delays between each switch. When switching states, the script calls an UnityEvent that can drive other behavior. This script will be used to randomly open or close doors, or to make lights flicker.

A second system will be a volume based trigger system, that can invoke UnityEvents as well, based on either the Nurse, Patient or both players entering or leaving the volume.

Lastly, all these rudamentary control scripts will be enabled or disabled through a master state manager script. This script will keep track of player progress, and make sure puzzles cannot be skipped / sequence broken.

## Multiplayer system
### The netcode library
For our multiplayer system we decided to go with Unity's netcode as it's from unity self it's easy to implement. Netcode for gameobject's is unity's succesor for UNet. It's based on the same system but has some quality of life improvement and is easy to write clean and readable code. 

### The transport
Unity netcode has it's own default transport but as we can't open the network ports at school we decided to use a relay server from photon. While our development location is blocking connections to the photon server's we are able to work around it using mobile hotspot.

due to technical limitations in the development enviroment we are using 2 transports

**[PhotonTransport](https://github.com/Unity-Technologies/multiplayer-community-contributions)** for networked testing on different network's or the same network.

**NetCodeTransport** is used for testing on 1 device as we don't require an outside connection.

### Networked components and utils
**NetworkedObjectVisibility**

This script can be used to change visibility or rendering per client, for our game we needed some objects to be only visible for the patient player, which this script can be used for. The script it self does not enable or disable the rendering, you can deside what to-do based on visibility by using it's events.

<img width="293" alt="image" src="https://user-images.githubusercontent.com/53999981/234530683-0aad230d-5a93-4d9c-8bee-b172eac16c5a.png">



**PlayerOwnershipHandler**

Certain objects should be owner by one player while other's should be owned by anoter, using this script we can deside whether the patient or nurse player own's an object, this can be used for the player object's themself or for object's that should only react to one of the players.

<img width="298" alt="image" src="https://user-images.githubusercontent.com/53999981/234531067-320f8461-b16f-44af-ba82-b2aa0c6fcc3d.png">


**NetworkEvent**

Networked event is a utility class that makes it easier to listen to and call networked events. Rather then doing multiple clientRpc's and serverRpc's to call events you can simply initialize a NetworkedEvent which will internally uses UnityEvents, these event's will then be called when you invoke the NetworkedEvent.

There also is support for only doing certain actions on the server or only certain actions on the client
Called is invoked on both the server and the client

<img width="301" alt="image" src="https://user-images.githubusercontent.com/53999981/234531872-8824bb34-1dea-4b74-ac8c-3d36f8d5c9dc.png">


**NetworkedSceneLoader**

When networking we sometimes need to change scene's from the start-menu to the actual map or from the map to the end-screen. Using this utility class we can change the scene using UnityEvent's and don't need to manual change in the code itself.

<img width="296" alt="image" src="https://user-images.githubusercontent.com/53999981/234532497-861924d3-1cfc-43db-bcc8-9a56c2e84f38.png">


**NetworkedTriggerVolume**

This class works the same as the TriggerVolume, the only difference it that's it's networked and called on every client.

<img width="286" alt="image" src="https://user-images.githubusercontent.com/53999981/234532700-ca491406-513f-4365-88a6-05ae6041504a.png">


**ServerOnlyObject**

This object does not have any settings, the only thing it does is enabling or disabling the object based on whether you are the server or not.


## Audio systems
Audio is a key aspect for any good horror game. As such, we are designing a audio cue system that will be responsible for selecting the correct audio files to be played at the right times. For example, depending on the speed at which a door is being closed, a different sound effect may be selected to make a door being closed softly sound different from a door being slammed shut. This will be done through a scriptable object, which will have basic logic to pick from among an array of audio clips with different methods.