## Automatic Light Control

Status: Tested in the Wokwi simulator.

## Objective

Create an automatic lighting system that switches an LED on when the surrounding environment becomes dark.

## Components

- Arduino Uno
- Photoresistor (LDR) sensor module
- LED
- 220 Ω resistor

Wiring

- Sensor VCC → 5V
- Sensor GND → GND
- Sensor AO → A0
- Arduino pin 9 → resistor → LED → GND

## Implementation

The system uses a photoresistor module to detect changes in ambient light.

The Arduino reads the sensor output through analog pin A0 using "analogRead()". The resulting value is compared against a predefined threshold of 500.

In the Wokwi sensor configuration used in this project, the reading increases as the environment becomes darker. When the reading exceeds 500, the condition evaluates to true and the LED switches on. Otherwise, it remains off.

This approach uses a simple threshold comparison to convert an analog sensor reading into a digital output state.


## Challenges

The main challenge was translating the original idea into a practical circuit.

I initially found it difficult to understand how to reproduce the behaviour of familiar real-world automatic lighting systems using a much simpler Arduino setup.

Although industrial lighting systems provide useful examples, their configurations and operating principles can differ considerably from a beginner-level implementation.

The solution was to simplify the concept and focus on the essential mechanism: detecting ambient light and switching an LED according to a predefined threshold.

## Simulation 

https://wokwi.com/projects/484571079644731393
