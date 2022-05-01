# Goal: 
My project is to make a video game by using arduino. 

This game is able to be played with two kids, so that they can enjoy their time together. 

I plan to design a Ping Pang game. 

Children could use buttons to control two rackets and move it up or down on the screen. 

They will try to catch the ball and kick it back to the other one. 

If one person is not able to take the ball, then we will give the winer one point, and start the game again. 

The one who gets 7 points first is the winner.

***


## Materials:
A OLED screen

An Arduino Uno

4 buttons

Several wires

several resistances

***

### Design: 
I separated my code to 3 parts, for each part will control one situation of the game.

The first part ask users click random button to begin the game.

The second part has a ball and two rackets in it.

After some delay, the game will start and the ball will move to one player.

If a player catches the ball, it will change the moving direction to the opponent.

If the other user catches too, then just change another direction of the ball.

For the third part will begin after the user wins once, and show who gets points.

After counting the points it calls the second part start again.

The game ends when a person gets over 7 points.



