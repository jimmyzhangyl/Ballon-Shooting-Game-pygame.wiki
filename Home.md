Welcome to the Ballon-Shooting-Game-pygame wiki!


Code breakdown:
For a simple attempt at a shooting game, few elements are essential: Player, Target and Bullet. The core logic here is the player fires bullets to hit the targets. Once a hit player can earn a score. To be more specific from the coding aspect, the player object contains a fire function, once called it will generate a new bullet object and we apply object box collision tests for each bullet and target. 

To make it looks like a game, we used the pygame framework, which is an extensional python library with tons of helpful features to make developing game simple. We used several features as listed below:
>>game loop
>>sprite which is the game-specific object with predefined functions to handle img, updates and collision
>>sound effect

File Structure:
Parent folder
>assets
>>img
>>sounds
config.INI
balloon.py

Functions Wish To Add:
> 1. Press ESC to pause the game
> 2. End game scene(Include a scoreboard)