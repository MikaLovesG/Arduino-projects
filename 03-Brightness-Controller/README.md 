## Brightness Controller

Status: Tested in the Wokwi simulator.

## Objective

Control the brightness of an LED using a potentiometer.

## Components

- Arduino Uno
- Potentiometer
- LED
- 220 Ω resistor

Wiring

- Potentiometer VCC → 5V
- Potentiometer GND → GND
- Potentiometer SIG → A0
- Arduino pin 9 → resistor → LED → GND

## Implementation

The project uses a potentiometer to provide a variable analog input.

The Arduino reads the voltage from the potentiometer through analog pin A0 using "analogRead()". The resulting reading ranges from 0 to 1023.

Since "analogWrite()" uses an 8-bit PWM value ranging from 0 to 255, the program divides the analog reading by 4.

The converted value is then sent to pin 9, which supports Pulse Width Modulation (PWM).

PWM controls the LED's apparent brightness by changing the proportion of time the output signal remains HIGH during each cycle.

## Challenges

Although this project uses a concept similar to the previous automatic lighting system, implementing it required a different approach.

The previous project relied on comparing a sensor reading against a fixed threshold. Here, the objective was to translate a continuously changing analog input into a variable output.

I initially expected that the previous implementation could serve as a direct starting point. However, switching an LED on or off and controlling its brightness require different approaches.

The main challenge was understanding how to connect the potentiometer's analog readings with the PWM output.

## Simulation 

https://wokwi.com/projects/484571266195868673