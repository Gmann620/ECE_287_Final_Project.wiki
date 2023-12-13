Our main 'problem' was the creation of a first person shooter on the hardware of an FPGA (field programmable gate array), 
specifically the DE2-115 board using Verilog as the programming language. 
We wanted to take user input to interact with other objects that exist within the program, 
creating consequences for the user (either a collision with a 'bad guy' or death of the user). 
	
We needed to take two different user inputs, point (look in three different directions) and shoot (collide with 'bad guy') in order to create consequences / to interact with other existing objects within the game. 
The existing objects include 'bad guys' which need to move toward and hit or take health from the player; 
the player which will need to stay motionless besides looking in different directions; 
and the projectiles that will come from the player and collide with bad guys 
in order to remove the existence of the bad guy it collides with. 
	
AUDIO INPUT: Instead of using a button to shoot our projectiles at the enemy, 
we chose to use a mic and audio input to create a projectile. Every time there is a 'scream' into mic, 
a projectile will be created and will continue to move forward (increase in y value) until there is a collision with an enemy, 
at which point the projectile and the enemy will dissipate. 
	
In order to start the game and end it, we will use both the health of player which should be determined by collisions with the player and the bad guys, as well as a clock within the program. If there are less than a deadly amount of collisions than the game will continue to be playable until the clock runs out, or the clock should stop and the game will end if there are more than a deadly amount of collisions with the player. 
	
We also come with the issue of display.  We will need to use a VGA (video graphics array) to connect the hardware to a monitor in order to visualize gameplay for the user. This requires its own set of code in order to translate the code we will create to take user input and create output, so the output is able to be communicated with the user. We need to have three main, immovable displays: start screen, game background, and ' game over' end screen. We also need existing objects to be displayed and moveable on the screen: projectiles, character, and bad guys. Bad guys will need to move down the screen toward a character and projectiles up toward the bad guys (change in y) and the character needs to be able to move left right and center to aim at different bad guys (change in x). 
