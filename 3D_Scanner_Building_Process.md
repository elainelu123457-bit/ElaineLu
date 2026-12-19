# 3D Scanner Building Progress
## Building Progress

### Completed
- Gathered the Arduino Uno, A4988 stepper motor driver, stepper motor, breadboard, and jumper wires.
- Positioned the A4988 across the center gap of the breadboard.
- Identified the functions and positions of the pins on the A4988.
- Connected the STEP and DIRECTION pins to Arduino digital pins 2 and 3, respectively.
- Connected the VDD and GND pins to the Arduino.
- Connected the RESET and SLEEP pins and left MS1, MS2, and MS3 disconnected for full-step operation.
- Used male-to-male jumper wires to connect the stepper motor's female connector to the breadboard.

<img width="1707" height="1280" alt="9271796234530_ pic" src="https://github.com/user-attachments/assets/dbb42556-95e4-49e3-a6df-5cc62d7c19f8" />

### Not Yet Completed
- Verify the wiring and identify the correct motor coil pairs.
- Obtain and install a 100 µF capacitor to protect the driver from voltage spikes.
- Connect the external 12V power supply.
- Obtain a screwdriver and verify or adjust the driver's current limit.
- Upload the Arduino code and test the motor's speed and direction.

The circuit is currently partially assembled. I have not powered or tested the motor because I am missing the capacitor and have not verified the current limit.
