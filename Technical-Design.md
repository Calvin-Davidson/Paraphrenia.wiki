[Home](https://github.com/Calvin-Davidson/Paraphrenia/wiki)

# Introduction

To ensure a proper realisation of the product, we designed all our technical systems in advance, and document these designs as a guide for implementation.

# Technical design

The technical design of this game can be split up in a few different parts:
* Patient player
* Nurse player
* Ghost
* Event scripting
* Multiplayer system
* Audio systems

## Patient player
The patient player does not have any inherent player movement system. What it does have is a basic camera controller which has limited yaw and pitch inputs, as well as the ability to press certain buttons to have the character nod, shake their head, lean into preset directions, or scream to get the other player's attention.

## Nurse player
The nurse player has basic movement which includes a player and camera controller. The camera has a simple pitch limit. The Nurse also has the ability to pick up the Patient's wheel chair. To simplify development, we simply merge the rigidbodies of the two players during movement. Lastly, the Nurse gets chat input to communicate with the Patient.

## Ghost
The ghost has a simple AI that drives its actions. Based on trigger volumes, we can drive where it can and cannot roam, and/or force it to do certain actions we want it to perform so it provides the information the players need to solve the puzzles.

## Event scripting
We will be building basic systems that allows us to script behavior at a very high level within our level design. One example is our timer script. This script simply alternates between an on and off state, with random minimum and maximum delays between each switch. When switching states, the script calls an UnityEvent that can drive other behavior. This script will be used to randomly open or close doors, or to make lights flicker.

A second system will be a volume based trigger system, that can invoke UnityEvents as well, based on either the Nurse, Patient or both players entering or leaving the volume.

Lastly, all these rudamentary control scripts will be enabled or disabled through a master state manager script. This script will keep track of player progress, and make sure puzzles cannot be skipped / sequence broken.

## Multiplayer system
For our multiplayer system we are prototyping various systems, all based on Unity's netcode. We are attempting P2P direct connections, but also a Proton server, but also a local host system so we can test multiplayer behavior on a single device. Our goal is to make a system that allows players to play without being forced to be on the same network.

## Audio systems
Audio is a key aspect for any good horror game. As such, we are designing a audio cue system that will be responsible for selecting the correct audio files to be played at the right times. For example, depending on the speed at which a door is being closed, a different sound effect may be selected to make a door being closed softly sound different from a door being slammed shut. This will be done through a scriptable object, which will have basic logic to pick from among an array of audio clips with different methods.