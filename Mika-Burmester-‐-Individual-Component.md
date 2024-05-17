# Electrifying the Flippers

Originally, I was going to work on an elevated track that would lead from the back of the machine to a point on the playing field. After our initial proposal, our group reconsidered the track and decided it might overcrowd our playing area, so I redirected my focus to electrifying the flippers.

# Component Design

To electrify the flippers, I purchased two 12V solenoids and two arcade buttons. Each solenoid is wired to a button in series so that each solenoid is activated when the corresponding button is pressed. To power the solenoids, I first tried to use a 1A power supply, but I realized the solenoids needed 5A to 10A of current to function. Because of this, I added a 12V 5Ah battery to provide the extra current needed. The battery plugs into a 12V to 5V converter with the solenoids connected to the 12V side. This connects the solenoids to power and allows for additional 5V components. The image below shows the setup I used to prototype the flipper system.

![Flipper Prototype](url!!!)

