# 3D Scanner Progress Log 2

### Overall Plan

I plan to work with Michelle to build a 3D scanner. One motor will rotate the object, and a second motor will move the ultrasonic sensor up or down. We’ll use distance readings from different angles and heights to create a 3D model.

### Progress So Far

I started building my own distance sensor circuit on a breadboard and worked out how the A4988 driver would control the stepper motor. I learned that the Arduino sends signals to the driver to control the motor’s steps and direction, while a separate power supply provides power to the motor.

I had a 12 V adapter, but I couldn’t get the barrel jack converter I needed to connect it to the circuit. I was also missing a few other parts, so I couldn’t test the motor. I took my circuit apart and decided to continue the project with Michelle.

### Next Steps

Michelle and I will check which parts we have and test each motor separately. Once both motors work, we’ll scan one layer by rotating the object one step at a time and recording a distance reading at each angle. Then we’ll move the sensor to a new height and repeat.
