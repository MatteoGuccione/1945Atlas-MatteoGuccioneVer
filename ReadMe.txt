1945 Atlas- Matteo Guccione ver.
Simple recreation of a shooter game using 1945 atlas in which you, the player, is tasked with eliminating as many enemy aircrafts as possible before your inevitable demise

Enemies are able to move diagonally and horizontal but are never able to go up and they are considered as escaped (no penalties but at least you don't have to worry about enemies shooting where you are not able to reciprocate).
As for the player you are only able to shoot ahead of yourself

As for collisions:
Enemies colliding with the player or viceversa makes the player lose a life, lose his ability to control the plane for a few seconds but in this time he is invincible while the enemy is instantly destroyed
Getting hit by an enemy bullet triggers the same collision as the enemy one
An enemy getting hit by one of your projectiles triggers an explosion effect on the enemy while he proceed to die
An enemy bullet getting hit by a player bullet or vice versa makes both bullet disappear

As for the UI
Bottom left are the remaining lives of the player
At the center is the score which increase of 10 every time you destroy an enemy aircraft

Controls
Up- Up arrow
Down- Down arrow
Left- Left arrow
Right- Right arrow
Space- Shoot


Developers Notes

To start the game either go into the bin folder and click on 1945Atlas.exe or run this command:
.\bin\1945Atlas.exe
To run the test instead run this command
.\bin\test.exe 

Project structured in different managers (expect for the player since we only have 1 player)
Updates and Draws and Spawn are managed by the respective managers

Each manager has this functions:
Manager_new for creating and allocating in memory the respective managers and the array needed
Populate_array needed to actually instanciate the needed "objects" for the manager
Spawn which actually spawn on screen the respective "object" 
Update which updates all the active "objects" using their respective function
Draw which draws all the active "objects" using their respective function

Obviously there is pooling for both enemies and bullets, they are not created every single time, they are just placed on a random part of the upper screen and set as active, but they always exist somewhere in the program even if not visible

Main is only used for inits and update and draw functions

Island are spawned modifying 4 indexes of the sea manager with the right index to sell the illusion that a single island spawn while in reality 4 sea pixels were modified

Player speed cannot be lower than 10, otherwise you can't go up and down, I don't know what is causing this
The game is best played in 640x420 resolution, the program can support higher resolution but the assets will not be scaled up, especially notable on the random island which at higher resolution are way harder to see
Could have probably have handled the bullet manager better, i tried to use only one array for both the player and enemy bullets but it was giving me too many errors so i decided to split it into two different arrays
Unfortunately i am not proficient with using atlas for getting sprite for the game so in many cases you can see some white lines especially during enemy movements
Ui is lacking in the graphic department, i had many problem with trying to spell score and at some point for the lack of time i decided to give up and concentrate on more important part of the project  

