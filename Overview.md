A little overview about all scripts and what they do

# General
Scripts that are used in all scenes of the game
### Serial Script
* Communication between the Unity Game and the mat. If you dont use the mat, just comment all functions to disabel script.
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
## Onboarding Check Win
## Onboarding Learning
## Onboarding Script
## Skip Onboarding
## Steuerung Onboarding

***
# Level Main
The main Scene of the game. 
## Animator Canvas
Script to call functions from other Scripts via Animator
## Blinking Script
## Countdown Script
## Heart Script
## Hint Script
## Ignore Script
## Leave Game
## Rest Level Script
## Teleport Script
## Verlagerung Statisch


