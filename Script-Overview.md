A little overview about all scripts and what they do

# General
Scripts that are used in all scenes of the game
### Serial Script
* Communication between the Unity Game and the mat. If you don't use the mat, just comment all functions to disable script.
### Frame Rate Script
* Just a little Script to display the Framerate for debugging




***

# Idle Screen
When there is no interaction with the game

### Animator Idle Screen
* Script to call functions via the Animator. -> Turn on lights, load next Scene

### Leave Idle
* Script to check if the player is gone. If there is no one on the mat, it will reset the game

### Start Script Serial
* Animates the spotlights if someone is standing in the mat
* handle inputs from the mat
* Send right states to the mat for the LEDs

### Start Script
* The same like "Start Script Serial" but without serial communication




***

# Onboarding
Little tutorial at the beginning of the game

### Onboarding Learning
* Game control for the first part of the onboarding
  * diffrent timing than default control
* Serial communication
* Trigger for Animation

### Steuerung Onboarding
* Game control in the second half of onboarding
* handels input data from mat
* Serial communication

### Onboarding Check Win
* As the name said: Checks if the ball is in the shell

### Onboarding Leave Script
* Check if player is gone, if there is no one on the mat for like 10s it will reset the game
* Serial Communication
* Trigger for animation

### Onboarding Script
* Animator Script to call Functions of other Scripts via animator

### Skip Onboarding
* Checks at the beginning card of Onboarding if player jumped to skip Onboarding. If true it will load next scene


***
# Level Main
The main Scene of the game. 

### Animator Canvas
* Script to call functions from other Scripts via Animator

### Blinking Script
* Let the ball und shell shine bright at the beginning of each level 

### Countdown Script
* Does a countdown before entering the scene

### Heart Script
* UI Animation
* Responsible for all UI-Animation triggers 
  * Level done/ time over/ all level done/ game over
* UI Input like level-Timer, Heart bar, level Indicator
* Serial communication
* Main Functions:
`void timeFunction()` ` void checkTimeOver()` `void gameOverFunc()` `void tryAgainFunc()` `void youWinFunc()` `void wellDoneFunc()` `int calculateStars()`

### Hint Script
* Gives a hint if the player should jump, but isn't doing anything
* Starts corresponding UI Animation
### Ignore Script
* Ignores colliders of given GameObjects (for moving obstacles)

### Leave Game
** Check if player is gone, if there is no one on the mat for like 10s it will reset the game
* Serial Communication
* Trigger for animation

### Rest Level Script
* Resets all level after "no time left"

### Teleport Script
* Checks  if level is done (if ball is in shell)
* Teleports ball to the next level
* Blend in/out indicators (direction, direction Time, jump force)

### Verlagerung Statisch
* Game control 
  * shift weight for direction
  * jump to shoot the ball
* Handels input data from the mat 
* displays the right indicators
* serial communication



