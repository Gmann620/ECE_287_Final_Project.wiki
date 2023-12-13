For our design, we used a top module with an FSM in order to instantiate all other modules, reset, start and end the game. We used three basic states: start, update and gameover. 

During the update stage, all of the other modules will be instantiated, so the enemies will be created, the player will be able to look and shoot and the x, y and health values will be updated until the game is reset or send to game over. 
It will be sent to reset if the user manually resets the game with a reset switch or if they collide with an enemy that has made it way into the player position or if the clock runs out. 

we created separate modules for enemy movement (which can be instantiated three times to create three enemies at different x positions) , health which updates at each collision, user movement (which is created by switching between three x positions), a projectile handler (which uses the mic to create the projectiles which move until the collide with an enemy or make their way to the end of the screen).

We used a VGA we found online to create a display with minimal edits to the vga.