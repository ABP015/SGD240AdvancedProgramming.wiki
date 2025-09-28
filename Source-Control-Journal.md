# Task 2
## Note:
Multiple Player Characters have been created to prevent issues with having numerous types of wall-running on a single character.

**BP_ThirdPersonCharacter_Spiderman** is able to free-run along walls in any direction. No Gravity is applied.

**BP_ThirdPersonCharacter_CalKestis** is only able to run forward along a wall. Gravity is applied and will drag the player down in an arc. The player is able to jump between walls so as not to lose momentum and fall off.

## Sprint 1: Spiderman
First, I created a new project using Unreal Engine's third-person template. I used the default third-person player character as a starting point for my code. 
### Commit 1: Wall Walking
Attaching To The Wall

* Bind a new event to the left shift button. This will be called so the player can attach to walls.
* Using the actor’s location as a starting point, get a Line trace by channel for collision detection. Then, using the actor’s forward vector and multiplying it by 200, this will determine how far away an object should be from the player before the line trace registers a hit.
* Then set the player's gravity direction by inverting the normal so the player character faces the surface that it impacts.
* Using the move component, I was able to adjust the player's rotation to slide onto the wall instead of an instant snap.
* Create a new Boolean OnWall. If OnWall is true, the player character's gravity direction and walk speed will be changed.

Detaching from the wall

* Created a new custom event, OffWall. Using the Boolean OnWall, if it's set to false, call OffWall and set gravity direction, rotation, and walk speed back to default.
* Configure jump input so that when OnWall is true and the jump button (spacebar) is pressed, OffWall is called.

## Sprint 2: Continuing Spiderman
### Commit 2: Movement Configuration
 Configuring movement controls

* Created new event WallMovement
* Collapsed default movement controls into a node, and if OnWall is false, the player will use default movement controls. If OnWall is true, use the new event WallMovement.
* Using a new line trace to detect whether or not the player is still on a wall. If they aren’t call OffWall.
* If OnWall is true, the player's movement will change to run along the wall using WASD, using the actor's forward vector and right vector. The player will only be able to walk in the direction they're facing. WASD only changes character rotation.
* In the Animation Blueprint (ABP_Manny), changed the vector length xy to just the vector length to allow the player character to use its full range of movement whilst on the wall. As ground speed is calculated from only x and y by default, it prevents the player character from using its full walk animations when on the z axis.
* Used the forward vector of the camera to configure the controls so the player character follows the direction the camera is facing when on the wall.
* If the player aims the camera directly at the wall, the character will not move as it is trying to walk “into” the wall. To get around that, I used a select vector to determine if the character's velocity is a certain speed, then set the controls to use either the actor's forward vector or the follow camera. Player character now only uses w and the camera to determine the direction the player character runs when on the wall.

* Ran into an issue where the character will only walk in a circle when on the wall. I later found the issue and detached it from the rest of the blurprints.

### Commit 3 (Inactive Branch)
*  Player character can now run along a sphere
*  Encountered a bug where the player character will detach from the wall
*  Fixed the issue of player characters' rotation not going back to normal when detaching from the wall
*  Encountered a few issues whilst working on this section, so I decided to branch from an earlier commit and continue from there. I didn't roll back and delete it as I was planning to go back and fix it later.

## Sprint 3: Cal Kestis
### Commit 9: Wall Detection
Wall Detection
* Same as last time, bind to shift to a new event. This is called to attach the player character to a wall.
* Used sphere trace for collision detection.
*  branched off from the new event and set it to IsFalling. If it's true, call the trace, so the collision detection is only called when the player is in the air.
* Multiplied the actor's right vector by a new float DistanceToWall to set the trace to determine which side the wall is on. Duplicate the trace and multiply one by negative 1, so there are separate traces for the left and right side of the player character. This creates a collision detection on either side of the player.
* Created an enum for enumerators left and right to determine if the player character is on the left wall or the right wall, utilising the traces.

Attaching to the wall

* In BP_ThirdPersonCharacter_CalKestis BeginPlay, promoted the capsule components radius to a variable CapsuleRadius.
* Created a custom event MoveAlongWall and created a new sphere trace using the capsule radius, along with the actor's location and a whole bunch of math to determine how close to the wall the player is.
* Used the break hit result, so if it does hit, it will determine the distance between the character capsule and the wall.
* Used a world offset to ensure the character snaps to the wall at a certain distance.

### Commit 10: Gravity

Wall Running and Timer

* Used a wall trace normal and the cross product to ensure the player is facing the correct direction when on the wall using a select float. 
* Made a vector using only the x and y, as the z is not needed yet, and set the movement mode to flying when the player character is attached to the wall. 
* Set a timer by a new event, MoveAlongWall, looped the timer, and adjusted the time as needed. The player can now run along the wall.
* Promoted the timer to a variable RunTimer, and added a delay. Created a new variable, RunDuration (controls how long the player is on the wall before falling off, and I had to adjust the values a few times to get the player to stay on the wall for a reasonable amount of time), I called a new function, StopWallRun.

Start Wall Run

* Created a new event StartWallRun, and if wall running is set to true, movement mode will be changed to flying.
* Called StartWallRun before the timer by event MoveAlongWall
* Changed the acceleration and max fly speed of the Player Character to 2000 when on the wall, so the player runs slightly faster than normal on the wall

Stop Wall Run

* Created a new function, StopWallRun, and added a clear and invalidate timer. Set the wall running.
* When StopWallRun is set to true, changed max walk speed back to its default value (600), and created an enum for movement mode and set the movement mode back to falling when the timer ends.
* Set acceleration back to default.
* This sets movement and acceleration back to default when the player is no longer running along a wall.

### Commit 12: Arc The Run

Ending the wall run

* In the MoveAlongWall function, called StopWallRun, set the movement mode to falling if OnWall is false.
* Branched from MoveAlongWall, and using velocity and vector length, if it's greater than .5 (less than .5 would be standing still, eg, stopped by an obstacle), if set to true, continue wall run, etc. If set to false, it calls StopWallRun.

Arcing the run

* Created a float ArcAmount and a Boolean ArcRun. Connect the ArcRun to a select float and connect that to the z value.
* Created 2 floats, one CurrentWallRunDuration and DropOffTime (set to 1)
* Set the CurrentWallRunDuration
* If the  CurrentWallRunDuration is greater than the drop off time, then subtract the  CurrentWallRunDuration from the DropOffTime and multiply that by the arc amount. Set ArcRun to true and plugged it into the Z axis. This creates an arc when running on the wall.
* In StopWallRun and set CurrentWallRunDuration to 0 so the timer for the wall run duration resets every time the player character jumps between walls.

Jumping between walls

* In MoveAlongWall, connected ArcRun to the branch (as it will check if we are arcing the run), if it's false, go to trace.
* If it's true, I used another branch (to check if the player is still in the air). If true, connected it to the trace. If false, called StopWallRun (set to walking).
* To check if the player is still in the air, I used the velocity, and if the z value is not = to 0, then the player is still in the air. Using the DropOffTime (add 1 second to the DropOffTime), and if it's greater than the current wall run duration. Connected both to an OR condition and then attached that to the branch. Now it will only check if the z-axis is greater than 0 after the wall run has begun to prevent the player character from detaching from the wall prematurely.


#old notes (delete later)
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