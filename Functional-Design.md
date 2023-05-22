[Home](https://github.com/Calvin-Davidson/Paraphrenia/wiki)

# Client Requirements

The client this project is being developed for is Linx Interactive. This company requested a co-op game with asymmetrical gameplay. This game could be played on any platform, with complete creative freedom for our team.

### Hard requirements
* 2 or more players
* Co-op only, no player vs player
* Game cannot be completed solo

### Additional requirements within the context of our game
* Online multiplayer

# Finalized functional concept

Our team came up with a Horror game concept for the client:

"Paraphrenia is played online, with two players. Both players play a different role in the game. The first player plays a mental health patient, called Edith Hall. The patient is restrained in a wheelchair. The Patient has the ability to look through the ghost's eyes and can see paranormal activity, which they must communicate to the second player in order to solve puzzles. The second player plays a nurse. The nurse can move the wheelchair around and ask the patient questions through "in-game" communication methods, though they can also walk around alone. The players need to communicate with each other to solve the various puzzles found in the psych ward."

# Functional design

The functional design of this game can be split up into a few different parts:
* [Patient player](https://github.com/Calvin-Davidson/Paraphrenia/wiki/Functional-Design/#patient-player)
* [Nurse player](https://github.com/Calvin-Davidson/Paraphrenia/wiki/Functional-Design/#nurse-player)
* [Ghost](https://github.com/Calvin-Davidson/Paraphrenia/wiki/Functional-Design/#ghost)
* [Puzzles](https://github.com/Calvin-Davidson/Paraphrenia/wiki/Functional-Design/#puzzles)
* [Multiplayer system](https://github.com/Calvin-Davidson/Paraphrenia/wiki/Functional-Design/#puzzles)

## Patient player
In our original concept, we wanted one player to be able to obtain information the other player could not, but be limited in the ability to act on that information. We decided to do this by limiting the Patient's ability to move and communicate. This takes form in the Patient player being restrained into a wheelchair so that they cannot move on their own, and giving them only basic body motions to use for communication, while the Nurse players gains text communication. After some testing, we found out that this would be too boring for the patient player and reworked their abilities. Now they have the ability to speak normally, and a [special ability](https://github.com/Calvin-Davidson/Paraphrenia/wiki/Functional-Design/#eye-switch-ability) where they can look through the eyes of the enemy, allowing the patient to deduce the location of the enemy. They are still locked in the wheelchair, and still maintain the ability to see paranormal activity that the nurse cannot see.

## Nurse player
The Nurse player is the one with the freedom of movement, so we had to figure out how to keep the players together. By limiting the information the Nurse can obtain in the puzzles, the Nurse becomes forced to keep the Patient player close to themselves. The nurse can do this by moving the wheelchair that the patient is restrained into. The Nurse can do so by interacting with the wheelchair. Other than that, the Nurse can also use text chat to communicate with the Patient, and the Nurse can pick up items related to puzzle elements.

## Eye switch ability
This ability was made to solve the issue where the patient's gameplay was too boring, and that the enemy was hard to evade. We wanted to give the patient an ability that allowed them to deduce the location of the enemy, allowing the players to evade it. This took shape as an eye switching ability, where the patient can look through the point of view of the enemy. In the first iteration, the patient could freely switch between eyes permanently. After pitching and showing the mechanic to the customer he found the mechanic too complex and said it remove's scariness from the game as you can continuously see through the enemy's eyes. We decided to test this with our test group, as we did need the ability to solve the aforementioned issues. During the test, we figured out that the ability definitely helped our gameplay, but needed some tweaking. We made it easier to use, but only allowed the player to use it for a limited time, punishing the players by giving the enemy their location if they did not deactivate the ability.

## Ghost
We decided we wanted to implement a driving force or time limit to keep the players on the move and to force them to continue solving the puzzles. We decided to turn this driving force into a source of information and story to solve multiple problems at the same time. This takes form as a ghost that roams the building and leaves evidence that the players can use to solve the puzzles, while at the same time presenting a threat to the players.

After some further brainstorming and [user testing](https://github.com/Calvin-Davidson/Paraphrenia/wiki/User-tests#user-test-1). We found that most players did like the ability but found it to be "overpowered". The changes we decided to make was to limit the amount of time you can look trough the enemies eye's, after you reached the limit you will be forced out and the enemy knows your exact location. There is also a cooldown of around 30 seconds so you can not continuously switch back and ford. 

## Level design

#### Initial level layout

<img width="600" alt="image" src="https://github.com/Calvin-Davidson/Paraphrenia/assets/53999981/373482ee-5aa0-4d0f-8fa4-c396e056cb3d.png">

The design went over 3 iterations, where with the first option we felt that only needing to find 1 keycard would be too easy, after splitting it up into 2 keycards we had more options but did not want the player to have to search everywhere. So there are 3 keycards in total, and you only need to find the first one. And the second and third keycards do the same thing. 

<img width="396" alt="image" src="https://github.com/Calvin-Davidson/Paraphrenia/assets/53999981/0da6b91a-79c7-4d3d-bdff-34106b5d687a.png">
<img width="396" alt="image" src="https://github.com/Calvin-Davidson/Paraphrenia/assets/53999981/fd55d64b-46d1-44cc-8edc-2c1ef4f73db4.png">

Making these changes gave us the final level design for the keycard which looks something like this:

<img width="396" alt="image" src="https://github.com/Calvin-Davidson/Paraphrenia/assets/53999981/d140800c-a19e-4c88-b128-9930d6e02ccc.png">

## Puzzles

For puzzles our concepts were heavily inspired by escape rooms. Escape room puzzles require critical thinking skills and good communication. This is ideal for the goals of the game. Puzzles will either grant access to a new area by awarding a key, or will contain a clue for the next puzzle. Puzzle concepts we have so far include:
* Inserting a certain floppy disk into a PC to obtain a password to a door.
* Finding a key to a under a rug that the ghost moved, which allows the players to open a locked door.
* Find a Vodoo Doll with a pin pushed into its leg. Nearby is a dead body. In the body's pants pocket is a clue.
* There is a board with a few notes. The patient can see one highlighted, and must communicate that to the Nurse so the nurse can read that note and gain another clue.
* To enter the directions office you need a pin-code, the patient-player can see the keycode displayed on different papers on the wall. He needs to communicate to the nurse what the code is after which the nurse can insert it and enter the room.
* Simon says like puzzle where you need to follow a certain pattern, where the patient can see the pattern and the nurse can apply the pattern into the puzzle.
* Secret passage behind a bookcase, where you must interact with a book.

## Multiplayer system
As this game is co-op, we had to choose between various options for multiplayer. Because we want to limit what information can be exchanged between the players, we decided that we do not want to use split screen / local multiplayer systems, as the players could simply watch each other's screens. Instead, we will have the ability for the players to connect with each other online through a server.

For networking itself, we want it to be easy to start a server or join one. The player should not be bother with getting eachothers IP or port forwarding, instead working with simple lobby codes.

After joining the server or starting one we don't want fixed characters, the player should still be able to decide who plays as which character before starting the game. Once in game this should not be changable. 