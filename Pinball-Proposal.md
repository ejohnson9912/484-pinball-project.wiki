# 484 Pinball Project Proposal & Individual Portions
Erik Johnson, Mika Burmester, Sam Asebrook, Ryan Campbell


For our pinball project, we will be creating a battleship themed pinball machine. The first component we plan to implement is destructible battleships. Using limit switches, we plan to have a collection of ships the board that can be hit by the pinball. When a ship is hit, one of the LEDs on top of the ship will illuminate. The ships will have a certain amount of LEDs depending on their size. Score can be gained by hitting ships, with extra points awarded for sinking a battleship. The second component will be a sort of cannon that will either operate on a timer, the performance of the player, or a second player that is trying to stop the first player from winning. When the cannon is fired, a new hole will appear in the sand portion of the map, opening up the possibility of the marble falling through. This cannon may or may not be able to be destroyed, and will be able to be put in these holes in the playing field either randomly or as selected by the second player. We plan to create the holes in the playing field by having servo motors under the playing field that remove a circle of cardboard from the playing field. The third component will be an elevated track starting from the top of the board and go over one of the ships. When the ball is launched down the track, the ship below the track will be damaged. We also plan to include sound effects for events such as hitting ships, the cannon firing, etc.

To give the gameplay variation, we intend to add a hard mode where if a ship is hit more times than the number of LEDs on it, the score will be modified in some capacity (lose score, game over, etc.), and the LEDs on the ship may be reset. The cannon will also fire more often to increase difficulty. We also intend to add a left-handed mode that enables left handed play, which changes nothing because the controls are symmetrical. Finally, we may be implementing a two player mode where the second player has control over the cannon.

To implement the design, we will 3D print the various game elements such as our cannon and battleships, and integrate the necessary electronic components into them. To create the battleships, we will attach limit switches and LEDs to the ship models and wire them to a microcontroller that detects hits and controls the ship states and LEDs based on those hits. The cannon will be created similarly, and the holes on the beach will be implemented using a servo motor to cover and uncover the holes as necessary. To create the elevated track, we will use wire. There will be a sensor along the track that detects when the ball passes through for gameplay purposes. The cannon, servo, and track sensor will be connected to their own microcontroller. The two microcontrollers will be connected to a Raspberry PI which will handle the game state, sound, and other visual elements not dedicated to a microcontroller.


To show the individual parts we intend to work on, a Gaant chart is included below:
https://github.com/ejohnson9912/484-pinball-project/blob/main/484_Pinball_Battleship_Gaant.pdf

Original sketch of the pinball machine:
![uhhh its like a photo of a pinball design](https://github.com/ejohnson9912/484-pinball-project/blob/main/IMG_9233.jpg?raw=true)

