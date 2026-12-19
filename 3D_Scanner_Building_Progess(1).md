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

<img width="785" height="479" alt="Screenshot 2026-12-18 at 16 35 08" src="https://github.com/user-attachments/assets/a074964a-5fa1-4afb-b323-afceedf55a14" />

### Not Yet Completed
- Verify the wiring and identify the correct motor coil pairs.
- Obtain and install a 100 µF capacitor to protect the driver from voltage spikes.
- Connect the external 12V power supply.
- Obtain a screwdriver and verify or adjust the driver's current limit.
- Upload the Arduino code and test the motor's speed and direction.

The circuit is currently partially assembled. I have not powered or tested the motor because I am missing the capacitor and have not verified the current limit.
