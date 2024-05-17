# Overview of Final Implementation

## Hardware

### Scoring System

The hardware used in this scoring system was decided on in an effort to keep the entire system as straight-forward as possible. To start the game, and in turn the score tracking, the launch arm is pulled by the user. This situation is ideal since it is relatively easy to track when the arm is retracted, at least when compared to detecting if the ball has entered the play-field or not. To end the game, and in turn the score tracking, the ball leaves the play field through the hole between the two paddles. This situation, much like detecting when play begins, is ideal since it is relatively easy to track when the ball enters the pick-up area at the base of the board.

#### Game Start Detection

To detect when the launch arm is pulled back, there were many options explored. We explored a button on the arm that the user could press during the act of retraction, however that proved to be rather impractical and not very user friendly. When then explored using an optical sensor that rests under the launch arm, of which has a "fin" attached to its underside. This would have operated by having the fin glide through the optical sensor when the launcher is pulled back. This proved to not work very well in practice due to the precision necessary that was not easily realizable with cardboard. We instead opted for a limit switch. The arm of this switch was attached to the launcher via a rubber band that actuates the switch as the launcher is pulled back.

#### Limit Switches

To not only detect when the game is over (the ball leaving the play field), but to also detect when obstacles in the play field are struck by the ball, limit switches were the obvious choice for hardware. The limit switches operate on 3.3V output from the Arduino Mega, and have the ability to respond to physical stimuli better than optical or push-button alternatives.

##### Detecting End Of Game via Limit Switches

When the ball leaves the play field, it falls down to a platform for the user to reinsert it into the launch apparatus. Because of this, implementing a limit switch on the platform that the ball falls onto is a simple way to detect the ball's presence. With the limit switch being at the very base, when the ball falls it will strike it every time, resulting in an easy to activate and manage method of terminating the game, and subsequently the scoring.

##### Detecting Obstacle Strike via Limit Switches

When the ball is launched up the play field by the paddles, there are four obstacles ("battleships") that have the ability to be struck. Striking constitutes the ball activating the limit switch that is facing relative down on the play field. Moreover on this, each obstacle has a "health" of four hits. After one hit, the player is awarded 100 points. After two hits, the player is awarded 200 points. After three hits, the player is awarded 300 points. After four hits, the player is awarded 1000 points and no more points can be obtained from striking. Every obstacle on the play field utilizes this logic; additionally, if the player manages to fully deplete the "health" of every obstacle on the play field, then the health of every ship resets and points awarded for striking are doubled. Exploration into the development of this logic and its implementation into the system can be found later in this Wiki.

#### Screens

In the grand scheme of the system, not much information needs to be visually displayed for the user. However, score does in fact need to be, which is why my implementation of my system includes screens. During the prototyping phase of the project, an LCD screen was utilized to display information, and then the final implementation of the system utilizes OLED panels.

##### LCD Display (Prototyping)

LCD I2C was utilized via 5V, SDA, and SCL supplied from the Arduino Mega to display score calculations, high score records, as well as fun messages for the user such as "Hell Yeah! Pinball!" when the system is booted up and "Good Luck! You Need It!" (Copyright (c) 1990 Beam Software) when the player is actively playing the game.

##### OLED Display (Final Implementation)

OLED panels were utilized in the final implementation instead of the prototyped LCD I2C component due to voltage restrictions. The brightness of the LCD I2C was strongly reliant on the amount of voltage it had access to, and since the screen shared a voltage with other components in the system the brightness, contrast, and clarity of the screen would fluctuate depending on how many facets of the system were active at a given time. To circumvent this issue, OLED panels were implemented, which resulted in independent color, brightness, and clarity control on the same 5V, SDA, SCL supplied by the Arduino Mega. All that needed changed was simple syntax and the address of the screen, details regarding such can be found later in this Wiki.

### Flippers

To electrify the flippers, we used two 12V solenoids. To actuate the solenoids, buttons are attached to the sides of the box that a user can press. Since the solenoids require a high current draw, they are attached to a 12V battery that can provide up to 5 Amps of current. The image below shows the final assembly of the solenoids and switches used to power the flippers.

![Flipper assembly](https://github.com/ejohnson9912/484-pinball-project/blob/main/img/flipper_finished.jpg)

### Final Hardware Design

The final hardware design is shown in the following images. These show the completed design, the wiring of the design, and how the solenoids are attached to the flippers.

![](https://github.com/ejohnson9912/484-pinball-project/blob/main/img/CompletedPinball.jpg)

![](https://github.com/ejohnson9912/484-pinball-project/blob/main/img/BackWiring.jpg)

![](https://github.com/ejohnson9912/484-pinball-project/blob/main/img/InsideWiring.jpg)

## Software

### Scoring System

This project was fulfilled using a parallel approach; as hardware was decided on and developed, as was the software to tie the entire system together. The result was a cohesive program that features maximum compatibility and expert accuracy. Changes were made throughout the process, but the structure of the code retained its form and evolved.

#### Hardware Initialization and Operation

As discussed in the Hardware section of the Wiki, the hardware truly is what makes all of this possible. There were multiple components that needed to be coded into functionality.

##### Code for Start/End Components

Since the optical sensor that activates the scoring system and the limit switch that terminates it communicates through signal wiring, setting them up was very straightforward. To start, before the setup loop, the pin for the communication from the optical sensor was established:

`const int opticalSensorPin = A0;`

And then the same was done with the pin for the communication from the limit switch:

`const int limitSwitchPin = 2;`

And then within the setup loop, their roles on the Arduino Mega were established:

`void setup() {`

`  ...`

`  pinMode(opticalSensorPin, INPUT);`

`  pinMode(limitSwitchPin, INPUT_PULLUP);`

`}`

Their respective activations either start or terminate the scoring logic, which will be explained shortly.

##### Code For Screens

While the differences in the code will be explained shortly, it is necessary to mention the code that assembled the screens and allowed for them to communicate their fun messages and score information. Originally, the LCD I2C used was initialized using the _LiquidCrystal_I2C_ library:

`LiquidCrystal_I2C lcd = LiquidCrystal_I2C(0x27, 16, 2);`

And then fully compiled in the setup loop with a message to the player to get them excited to play:

`void setup() {`

`  lcd.init();`

`  lcd.backlight();`

`  lcd.setCursor(0, 0);`

`  lcd.print("Hell Yeah!");`

`  lcd.setCursor(0, 1);`

`  lcd.print("Pinball!");`

`  ...`

`}`

Later on in the code, both when game-play is started and game-play is concluded, the screen is used to convey information. For example:

`lcd.clear();`

`lcd.setCursor(0, 0);`

`lcd.print("Score: ");`

`lcd.print(score);`

`lcd.setCursor(0, 1);`

`lcd.print("High: ");`

`lcd.print(highScore);`

As will be discussed shortly, the code was transitioned from LCD I2C to Adafruit SSD1306 OLED panels to fix voltage constraints.

#### Score-Keeping

For the pinball game in its entirety, score is calculated off of two factors:

* Time spent actively playing

* Amount of obstacles struck

When earlier versions of the code were pushed, time spent playing was the only factor in deciding a player's score, which was strictly for development purposes as striking obstacles was always intended to contribute to the score as well.

##### Score Contributions From Time Spent Playing

When the optical sensor that determines if the launch arm has been pulled is activated, the system enters a state that is controlled by a boolean variable for whether or not the game has started. Such a state begins a timer that measures how long is spent playing the game:

`unsigned long startTime;`

`unsigned long elapsedTime;`

`bool gameStarted = false;`

`...`

`if (opticalSensorState == HIGH && !gameStarted) {`

`  // The launcher has been pulled back, start the game`

`  startTime = millis();`

`  gameStarted = true;`

`  `

`  display.clearDisplay();`

`  display.setTextSize(2);`

`  display.setTextColor(SSD1306_WHITE);`

`  display.setCursor(0,0);`

`  display.println("Good Luck!")`

`  display.setCursor(0,16);`

`  display.println("You Will Need It!");`

`  display.display();`

`  delay(1000);`

`}`

Once the limit switch that detects when the ball leaves the play field is activated, the system enters a state that is controlled by the same boolean variable for whether or not the game has started. Such a state terminates the timer that measures how long is spent playing the game, calculates the difference, adds to the score using a ratio of 10 points for every second, and displays both the player's score from that round and the high score for the game at that time:

`if (gameStarted && limitSwitchState == LOW) {`

`  // The limit switch has been pressed, end the game`

`  elapsedTime = millis() - startTime;`

`  gameStarted = false;`

`  `

`  // Calculate the score`

`  score = score + (elapsedTime / 100);`

`  if (score > highScore) {`

`    highScore = score;`

`  }`

`  `

`  display.clearDisplay();`

`  display.setTextSize(2);`

`  display.setTextColor(SSD1306_WHITE);`

`  `

`  display.setCursor(0,0);`

`  display.print("Score: ");`

`  display.println(score);`

`  `

`  display.setCursor(0,16);`

`  display.print("High: ");`

`  display.println(highScore);`

`  ...`

`}`

Once the scores are properly displayed, the score is reset to 0, and the score multiplier is reset to 1.

##### Score Contributions From Obstacles Struck

As discussed in the Hardware section of the Wiki, striking obstacles contributes to a player's score. There are four obstacles, each with a "health" that is equal to four strikes. The first strike on an obstacle contributes 100 points to the player's score, the second strike contributes 200 points, the third strike contributes 300 points, and the fourth strike contributes 1000 points. If the player manages to fully deplete the "health" of every obstacle on the play field, then all obstacles' "health" resets and score contributions resulting from collisions double. This detection, state, and calculation routine is managed by a boolean that alternates from false to true and back on repeat and an if statement to determine if a collision has occurred (such code was not my responsibility, my responsibility was to contribute to the player's score accordingly):

`if ((state_1 == 1 && state1_moved == false) || (state_2 == 1 && state2_moved == false) || (state_3 == 1 && state3_moved == false) || (state_4 == 1 && state4_moved == false) ) {`

`  score = score + (multiplier * 100);`

`  `

`  if (state_1 == 1) {`

`    state1_moved = true;`

`  } else if (state_2 == 1) {`

`    state2_moved = true;`

`  } else if (state_3 == 1) {`

`    state3_moved = true;`

`  } else if (state_4 == 1) {`

`    state4_moved = true;`

`  }`

`}`

The alternating boolean variable allows for the state machine to determine if the obstacle's health was affected and the system did not know. If this is the case, then the score is manipulated accordingly and the boolean is switched to prevent continuous score addition:

`if ((state_1 == 2 && state1_moved == true) || (state_2 == 2 && state2_moved == true) || (state_3 == 2 && state3_moved == true) || (state_4 == 2 && state4_moved == true) ) {`

`  score = score + (multiplier * 200);`

`  `

`  if (state_1 == 2) {`

`    state1_moved = false;`

`  } else if (state_2 == 2) {`

`    state2_moved = false;`

`  } else if (state_3 == 2) {`

`    state3_moved = false;`

`  } else if (state_4 == 2) {`

`    state4_moved = false;`

`  }`

`}`

This alternation continues until each obstacle has been collided with four times. When this occurs, as described earlier, the "health" of every obstacle is reset and score contributions due to collisions are doubled:

`if (state_1 == 4 && state_2 == 4 && state_3 == 4 && state_4 == 4) {`

`  state_1 == 0;`

`  state_2 == 0;`

`  state_3 == 0;`

`  state_4 == 0;`

`  `

`  multiplier = multiplier * 2;`

`}`

Once the game is terminated, the score from the time spent playing is added to the score accumulated from colliding with obstacles in the play field.

## Issues Experienced

Our largest issue with our design is the sensitivity of the limit switches. As the pinball itself is very light, it can often be difficult for the pinball to actuate the limit switches corresponding to the battleships and game ending limit switch. This led to some hits not being detected and factored into the score, and the game not ending when the pinball falls down. We attempted to offset this by adding rubber bands to the limit switches to make them more sensitive, which did help some, but not enough to guarantee a detection with each hit.

## Optimizations Made

#### Score Calculation and Printing

In early pushes, there were two issues with scores. First, there was a bug that resulted in the high score not always being properly displayed. Second, there was an uber-inflation of scores that was occurring. The bug was fixed in a two-step method. First, a function was generated to scroll text from right to left across the screen so that longer numbers could be properly displayed for the user:

`void scrollText(int row, String message, int delayTime) {`

`  message = message + "           ";`

`  `

`  for (int i = 0; i < message.length(); i++) {`

`    lcd.setCursor(0, row);`

`    lcd.print(message.substring(i));`

`    delay(delayTime);`

`  }`

`}`

Second, the message that was used to display the high score was changed from "High Score: " to "High: ", which allowed for more place-values to be displayed for the high score, subsequently decreasing the need for the function. However, it remained implemented as a backup:

`if (String(highScore).length() >= 11) {`

`  scrollText(1, " High: " + String(highScore), 500);`

`}`

The uber-inflated scores were dealt with by reducing the ratio of seconds spent playing to points earned to 10 points per second instead of the original 100 points per second.

#### Screen Types

Originally, this system was coded to utilize LCD I2C to display information. We kept running into an issue when connecting the scoring system to the Arduino Mega that controls the entire system that the screen would not always be able to fully display information. This was the result of a voltage issue, so we changed the hardware and the code from LCD I2C to Adafruit SSD1306 OLED panels. This resulted in an ability to display whatever information necessary and not have to stress voltage constraints within the system.

[Playtest Video](https://youtu.be/O8-SDnDbmb4)

## Price

This device required the purchase of several items to be able to develop a fully working system. A list of these prices is included below, with some rough estimates for certain items.

Pinbox 3000 - $50 <br>
Arduino Mega - $50  <br>
Limit Switches - $10  <br>
OLED - $4  <br>
RGB - $5  <br>
Solenoids - $36  <br>
Solenoid Buttons - $5.40  <br>
Solenoid Battery - $33  <br>
Solenoid Pins - $1  <br>
12V to 5V converter - $4.50  <br>
LEDs - $1  <br>
3D printing filament - $1  <br>
Breadboards - $5  <br>
Wires and resistors - $1  <br>
Piezo Buzzer - $0.25  <br>
 <br>
Total Price - $207.25