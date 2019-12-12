I was in charge of the scripts for all the menus and UI in general, the most complex being the script for the pause screen. 
There are 3 Main sections of the pause screen script: having the menu show up when paused/disappearing when unpaused (Pause Method), selecting from the different options and executing what they do (Selection Method), and showing which option is selected visually.

**Pause Method**
When the start button is hit it will:
-turn on a canvas holding the pause menu
-turn off the canvases holding the player UI so they don't overlap
-activate a boolean stating the game is paused
-activate a boolean stating that the main pause menu is open

**Selection Method**
When the joystick's moved up or down once it'll change the currentSelect int which represents what option on the pause screen's currently selected

When circle is pressed it will check which option the player's hovering over:
-if it's option one (continue) unpause the game
-if it's option 2 (controls) turn on the gameobject holding the controls menu and turn of the main pause menu
-if it's option 3 (quit) load up main menu

When X is pressed:
-if the main pause menu's open unpause
-if controls are open go back to main pause menu