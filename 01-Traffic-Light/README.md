# Traffic Light
Status: Tested in the Wokwi simulator.

## Project Overview

This project simulates a basic traffic
light system using Arduino.

## Components

- Arduino Uno
- Red LED
- Yellow LED
- Green LED
- Resistors

## Circuit Design

The circuit is configured using
Wokwi's diagram.json file.

## Implementation

The circuit uses three digital output pins to control the red, yellow and green LEDs independently. Each LED is connected to an Arduino output through a 220 Ω current-limiting resistor.

The program uses a custom function, "light()", to simplify the control sequence. It accepts two parameters: the output pin and the duration for which the LED should remain on. The "digitalWrite()" function controls the LED state, while "delay()" determines the duration of each stage.

The "loop()" function repeats the sequence continuously: red (4 seconds), yellow (1 second), green (4 seconds) and yellow (1 second).

The circuit configuration is stored in "diagram.json", which defines the components and their electrical connections in Wokwi.

## Challenges

The main difficulty was working with the circuit editor on a tablet. Dragging wires and adjusting connections was unreliable because of the device's limited performance and input precision.

Instead of repeatedly rebuilding the circuit through the graphical interface, I decided to define its configuration directly in "diagram.json".

Although this required learning the structure of the JSON configuration, it made editing and reproducing the circuit more manageable. This approach can also be useful when working with larger circuits containing many components and connections

## Simulation

https://wokwi.com/projects/484482313828970497