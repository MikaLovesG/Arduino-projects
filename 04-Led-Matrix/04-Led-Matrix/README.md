## LED Matrix Running Text

Status: Tested in the Wokwi simulator.

## Objective

Display a scrolling name or custom text message on an LED matrix.

## Components

- Arduino Uno
- Four chained 8×8 MAX7219 LED matrix modules

Libraries

- "MD_Parola"
- "MD_MAX72XX"
- "SPI" (Arduino library)

Wiring

- VCC → 5V
- GND → GND
- DIN → pin 11
- CS → pin 10
- CLK → pin 13

## Implementation

The project uses four chained 8×8 MAX7219 LED matrix modules to display scrolling text.

Two external libraries are used to control the display. "MD_MAX72XX" provides low-level control of the MAX7219 hardware, while "MD_Parola" provides higher-level functions for text positioning and animation.

The display is initialized using "display.begin()". The "display.displayScroll()" function defines the displayed message, scrolling direction and animation speed.

The "displayAnimate()" function updates the animation inside the main loop. When the scrolling sequence is completed, "display.displayReset()" restarts it.

The displayed text can be customized by replacing "VERONIKA" with another name or message.


## Challenges

The main difficulty was configuring the project correctly and understanding how external libraries are used in Wokwi.

During the initial setup, I mistakenly placed the Arduino code in "libraries.txt" instead of "sketch.ino". This prevented the simulation from running.

The issue came from confusing two separate files with different purposes: "sketch.ino" contains the Arduino program, whereas "libraries.txt" lists the external libraries required by the project.

Moving the program into the correct file and specifying the required libraries resolved the problem.

Once the configuration was corrected, the simulation ran successfully.

## Simulation 

https://wokwi.com/projects/484474986559307777