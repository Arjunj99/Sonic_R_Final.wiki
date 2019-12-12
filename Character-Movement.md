# Character Movement

Character Movement is an integral system in Tortolian Tourney. To do so, utilize a GameObject with a CharacterController component (originally this used to be a rigidbody). This GameObject will need a variety of systems, such as its way to check...
1. Max speed based on surface
2. Current speed
3. Inputs for movement
4. Surface Detection System
5. Animation Components
6. Angular and Forward Acceleration
7. Gravity and other Forces that affect the player
8. Power Up system to alter speed

Thus, you will need the following methods...
1. Jump
Data Type: Private Void
Method Description: Allows GroundedJump() if player is grounded, not in water and on the terrain layer. Allows SecondJump() otherwise. Also Regulates an animation boolean for falling. 



Modifier and Type	Method	Description
boolean	add​(E e)	
Adds the specified element to this set if it is not already present.


1 Link to a page on your project wiki. Create a page on your git project's wiki, and explain in detail a particular system or feature that you were responsible for. Write it as if you were trying to help a friend be able to recreate it without seeing your code or the game.
