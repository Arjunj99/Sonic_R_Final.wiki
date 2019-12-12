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

### **Method Name:** Jump

**Data Type:** Private Void

**Method Description:** Allows GroundedJump() if player is grounded, not in water and on the terrain layer. Allows SecondJump() otherwise. Also regulates an animation boolean for falling. 


### **Method Name:** Generate Velocity

**Data Type:** Private Void or Private Vector3

**Method Description:** Regulates or returns a Vector3 that denotes the players current speed based on Character Inputs. Additionally, regulates an animation boolean for running. (Advised to use an animation curve).


### **Method Name:** Grounded Jump

**Data Type:** Private Void

**Method Description:** Modifies a Vector3 so a player can do a Jump while on ground using CharacterController.Move method.


### **Method Name:** Second Jump

**Data Type:** Private Void

**Method Description:** Modifies a Vector3 so a player can use a double jump while in the air using CharacterController.Move method.


### **Method Name:** Generate Turn

**Data Type:** Private Void or Private Vector3

**Method Description:** Regulates or returns a Vector3 that denotes the players current angular speed based on Character Inputs. (Advised to use an animation curve).


### **Method Name:** Apply Gravity 

**Data Type:** Private Void

**Method Description:** Generates the force of gravity to the player when they are not grounded using CharacterController.Move method.


### **Method Name:** Apply All Inputs 

**Data Type:** Private Void

**Method Description:** Apply all values generated from previous methods to the CharacterController.Move method.


### **Method Name:** Set Input Axis

**Data Type:** Private Void

**Method Description:** Regulates a controller Input for script-wide access.


### **Method Name:** Check Terrain

**Data Type:** Private Void

**Method Description:** Checks what terrain and layer you are currently on, and changes you max speed based on that.


### **Method Name:** Set Input Axis

**Data Type:** Private Void

**Method Description:** Regulates a controller Input for script-wide access.


### **Method Name:** Check for Invert

**Data Type:** Private Void

**Method Description:** Reverses controllers based on power-up specifications.


### **Method Name:** Walk On Water

**Data Type:** Private IEnumerator

**Method Description:** Allows a player to increase their max speed on water for a few seconds.
