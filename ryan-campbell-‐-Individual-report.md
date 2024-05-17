# Battleships

For my portion of the project, I was responsible for the implementation of the battleships on the field. This was achieved in multiple parts. The first of these was creating a 3D model of the battleships to 3D print. These models had a total of 10 holes at the top, to be able to feed four LEDs and two securing pins through the ship to secure it to the playing field. Once printed, these ships had a slot in them to house their respective limit switches. The limit switches were used to detect a hit by the pinball, and were integrated with the Arduino EzButton library. Rubber bands were used on the switches to make them more sensitive. To assemble these ships, first the limit switches were placed under the ships, and the securing pins were used to hold the ships and switches in place. The LEDs were then inserted to be able to display when a hit took place on the ship. Yellow, green, red, and blue were used on the four respective ships.

![image](https://github.com/ejohnson9912/484-pinball-project/assets/79662351/f5a8bcd7-cb35-4ee5-9261-53c859c08e5c)

# Game Start

To be able to detect the start of the game, a limit switch was attached to the launcher via a rubber band. When the launcher is pulled back, the rubber band pulls against the switch to actuate it. This actuation is used to start the scorekeeping of the game. This switch was placed inside the machine directly besides the launcher, and secured with a pin in the same fashion as the battleships.

# Game End

To detect the end of the game, a limit switch was placed in the landing location of the pinball. By attaching a cardboard panel to the arm of the switch, the entire landing area for the pinball was covered. This switch was secured to the machine with a securing pin in the same fashion as the battleships.

# Wiring to the Arduino

To be able to connect all of my parts to the pinball machine, an Arduino Mega was used to be able to control all parts of the system excluding the solenoids. The wires for the game start switch, game end switch, LEDs, and battleship switches were wired through the body of the pinball machine. A breadboard was used to efficiently connect all of the necessary wiring to the Arduino. 

![image](https://github.com/ejohnson9912/484-pinball-project/blob/main/img/InsideWiring.jpg?raw=true)

![image](https://github.com/ejohnson9912/484-pinball-project/assets/79662351/bed5967a-37c3-42ab-bb40-f415ffc20efb)
