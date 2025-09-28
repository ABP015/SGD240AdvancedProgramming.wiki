# Task 2
## Note:
Multiple Player Characters have been created to prevent issues with having numerous types of wall-running on a single character.

**BP_ThirdPersonCharacter_Spiderman** is able to free-run along walls in any direction. No Gravity is applied.

**BP_ThirdPersonCharacter_CalKestis** is only able to run forward along a wall. Gravity is applied and will drag the player down in an arc. The player is able to jump between walls so as not to lose momentum and fall off.

## Sprint 1: Spiderman
### Commit 1
Attaching To The Wall

* Bind a new event to the left shift button. This will be called so the player can attach to walls.
* Using the actor’s location as a starting point, get a Line trace by channel for collision detection. Then, using the actor’s forward vector and multiplying it by 200, this will determine how far away an object should be from the player before the line trace registers a hit.
* Then set the player's gravity direction by inverting the normal so the player character faces the surface that it impacts.
* Using the move component, I was able to adjust the player's rotation to slide onto the wall instead of an instant snap.
* Create a new Boolean OnWall. If OnWall is true, the player character's gravity direction and walk speed will be changed.

Detaching from the wall

* Created a new custom event, OffWall. Using the Boolean OnWall, if it's set to false, call OffWall and set gravity direction, rotation, and walk speed back to default.
* Configure jump input so that when OnWall is true and the jump button (spacebar) is pressed, OffWall is called.

## Sprint 2
### Commit 2
* Configure's movement for character_bp running on walls
* Ran into an issue where the character will only walk in a circle when on the wall
* test to see if GitHub will commit changes after trying to fix the previous issue
### Commit 3
*  Player character now follows the direction of the camera when running on walls.
*  Player character can now run along a sphere
*  encountered a bug where the player character will detach from the wall
*  fixed the issue of player characters' rotation not going back to normal when detaching from the wall

## Sprint 3
## Commit notes
- new player character added so the code from the previous wall running doesnt interfere with this one
- added wall detection
- enumeration
- character snaps to wall
- why is he skidding??
-Player character now falls off wall after a short duration
- player character is now pulled down in an arc when running along the wall for a short duration
- player can no longer use WASD when running on wall
- character is now able to jump between walls

- Fixed issue of free wall running in circle
- Player character can now snap on/off sphere
- player character now automatically snaps to ground when close