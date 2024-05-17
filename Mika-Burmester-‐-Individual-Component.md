# Electrifying the Flippers

Originally, I was going to work on an elevated track that would lead from the back of the machine to a point on the playing field. After our initial proposal, our group reconsidered the track and decided it might overcrowd the playing area, so I redirected my focus to electrifying the flippers.

# Prototype

To electrify the flippers, I purchased two 12V solenoids and two arcade buttons. Each solenoid is wired to a button in series so that each solenoid is activated when the corresponding button is pressed. To power the solenoids, I first tried to use a 1A power supply, but I realized the solenoids needed 5A to 10A of current to function. Because of this, I added a 12V 5Ah battery to provide the extra current needed. The battery plugs into a 12V to 5V converter with the solenoids connected to the 12V side. This connects the solenoids to power and allows for additional 5V components. The image below shows the setup used to prototype the flipper system.

![Flipper prototype](https://github.com/ejohnson9912/484-pinball-project/blob/main/img/flipper_prototype.jpg)

# Finished Design

To finish the design, I integrated it into the pinball machine. To do this, I removed the hand levers for the flippers and replaced them with solenoids. To mount the buttons, I created a hole in the left and right side of the machine. The image below shows the components installed in the machine.

![Components in machine](https://github.com/ejohnson9912/484-pinball-project/blob/main/img/flipper_design.jpg)

To connect the solenoids to the flippers, I attached a short metal rod to the solenoids perpendicular to the direction of actuation. These rods pass through a hole on the flipper to actuate it. The image below shows how the solenoids are attached to the flippers. 

![Connecting solenoids to flippers](https://github.com/ejohnson9912/484-pinball-project/blob/main/img/flipper_connection.jpg)

To hold the solenoids in place, the frame of the pinball machine is used to provide a friction fit. The image below shows the finished assembly with the friction fitted solenoid.

![Finished assembly](https://github.com/ejohnson9912/484-pinball-project/blob/main/img/flipper_finished.jpg)

# Demo

This ![video](https://youtu.be/O8-SDnDbmb4) shows the flipper system in action.



