# LED Strip
For this project I wanted to use an LED strip to add the classic pinball element of flashing lights to the game. It felt incomplete without it. 
* WS2812B Individually Addressable LED Strip
![LEDCloseUp](https://github.com/ejohnson9912/484-pinball-project/assets/39468634/48a45916-6c91-43f9-892c-6895b7d308bf)

The LED strip I'm using is one that I had lying around from previous personal projects, I just cut it to fit in the playfield of the pinball machine. These LEDs are individually addressable which means that each LED can be controlled just from a singular data pin, very useful for the limited I/O pins we have on our Arduino. It runs through 5V and the brightness can be adjusted in real-time. 

In order to control the LED strip, I decided to use an Arduino library called FastLED. I've worked with this library in the past and it's relatively simple to setup. Just define the LED strip, and set the elements in the array to different colors. This means that with iteration of an array, you can make what looks like an animation to the human eye. 

This implementation worked great when prototyping the LEDs by themselves, but when I tried to use the OLED screen with the LEDs in the same file at the same time, the Arduino seemingly ran out of memory to supply text to the OLED screen and the LED strip at the same time. I am using an Arduino Uno to prototype it and it should theoretically work on the Arduino Mega we have for the pinball machine itself. If I have to scrap it, so be it.

![LEDLit](https://github.com/ejohnson9912/484-pinball-project/assets/39468634/1a8cb96e-2c58-42e9-ad1a-4b187d15199e)

# Piezo Buzzer
Sound is a crucial part to any pinball machine. Yes, the ball does make sounds on its own on the cardboard however I thought it would add to the completeness of the board if we had a starting sound and possibly a hit sound. I just used the included `tone()` command with the Arduino base library. This worked well for a little jingle before the game starts by adding some delay commands. 
![CombinedComponents](https://github.com/ejohnson9912/484-pinball-project/assets/39468634/084e28cc-9322-4581-8a2d-b05d285e36a7)

# OLED Screen

Originally, as mentioned in Sam's report, we were using an I2C LCD screen. It was effective, however when attaching the LED strip to the Arduino and changing colors, it adjusted the amperage able to be supplied to the LCD screen, causing it to flicker. I decided that since I had some OLED screens lying around from previous projects, that I would adapt Sam's LCD code to work with the OLED display instead as the screen looked more uniform and there was no messing with contrast on the potentiometer.

For this display I'm using [Adafruit's SSD1306 Library](https://github.com/adafruit/Adafruit_SSD1306/tree/master) It makes it extremely easy to interface with this display. I wrote a loop of code that allowed us to scroll through a line of text if it was too large to display on the screen all at once. 
```cpp
void scrollText(const String& message) {
    int textWidth = message.length() * (8.5); // Calculate the width of the text in pixels, including space between characters
    int xPos = SCREEN_WIDTH; // Starting position of the text off the screen

    while (xPos > -textWidth) {
        display.clearDisplay(); // Clear the display buffer
        display.setCursor(xPos, 0); // Set the cursor position
        display.println(message); // Print the message
        display.display(); // Update the display

        xPos--; // Move the text to the left
        delay(20); // Add a small delay to control the scrolling speed
    }
}
```
This worked pretty well, though I did have to mess around with the calculation of the width of the text. In my first versions of the loop, the full line of text wouldn't completely display. 
