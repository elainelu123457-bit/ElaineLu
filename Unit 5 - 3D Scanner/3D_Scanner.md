# 3D Scanner

Over the past four weeks, Michelle and I worked on building a 3D scanner using an Arduino, two stepper motors, and an infrared distance sensor. Our goal was to collect distance measurements from different angles and use those measurements to create a three-dimensional representation of an object.

I chose to scan my pencil case because it was readily available, relatively rectangular, and large enough for our distance sensor to detect.

## Starting with my 2D scanner

Before working on this project, I independently built a [2D scanner](https://github.com/elainelu123457-bit/ElaineLu/blob/main/spinning_2D_scanner.md) using a 28BYJ-48 stepper motor and an HC-SR04 ultrasonic distance sensor.

The ultrasonic sensor measured the time it took for a sound wave to travel to an object and return. I programmed the motor to rotate from approximately 0° to 180° and back, collecting distance measurements at approximately 10° intervals.

One difficulty I encountered was figuring out how to graph the measurements. Knowing the distance between the sensor and an object wasn't particularly useful unless I also knew the direction the sensor was facing when it recorded that measurement.

I modified my code to keep track of the rotation angle and used Excel to visualize my data.

I referenced this [ultrasonic sensor tutorial](https://howtomechatronics.com/tutorials/arduino/ultrasonic-sensor-hc-sr04/) to understand how the sensor worked.

Going into the 3D scanner project, I had some experience working with two-dimensional measurements and graphs. However, I had never worked with three-dimensional data or created a 3D scatter plot.

## Getting started with the hardware

I initially started working on the 3D scanner independently.

I followed the wiring instructions in [How To Mechatronics' A4988 stepper motor tutorial](https://howtomechatronics.com/tutorials/arduino/how-to-control-stepper-motor-with-a4988-driver-and-arduino/) and referenced [Pololu's A4988 wiring diagram](https://www.pololu.com/product/1182) to understand the different pins on the motor driver.

### Materials

- Arduino Uno
- Breadboard
- Two stepper motors
- Two A4988 stepper motor drivers
- Infrared distance sensor
- Jumper wires
- 12V power adapter
- Barrel jack converter
- USB cable
- Motor mounting attachments
- Capacitors for the motor power supply

I started by placing an A4988 motor driver across the middle gap of my breadboard. I connected the STEP and DIR pins to digital pins 2 and 3 on my Arduino and connected the driver's logic power and ground pins.

I also connected RESET and SLEEP together and left the three microstepping pins disconnected to operate the motor in full-step mode.

One thing I learned from following the tutorial was that the motors required a separate power supply. The Arduino communicated with the motor drivers, while the external 12V power supply provided the power necessary to operate the motors.

I got about halfway through building my circuit before realizing that there were no barrel jack converters left. Without one, I couldn't connect my power adapter to the breadboard using our setup.

I ended up taking apart my circuit and joining Michelle.

My earlier progress is documented here:

- [December 4 Progress Log](https://github.com/elainelu123457-bit/ElaineLu/blob/5b7c04298e7a81003eeabb48b5593f96a7f62a3d/scanner_project_update.md)
- [Initial Wiring Notes](https://github.com/elainelu123457-bit/ElaineLu/blob/main/distance_sensor.md)

## Assembling our scanner

Michelle did most of the physical assembly and wiring. She also wrote the initial Arduino code we used to test the motors before incorporating the distance sensor.

While figuring out how to position our motors, we looked at Ayaan and Patrick's build for inspiration. We realized that we had been using an incorrect attachment and made changes to our assembly.

Our scanner consisted of two stepper motors performing different functions.

- The bottom motor rotated the scanner horizontally.
- The upper motor tilted the distance sensor vertically.

Combining these two movements allowed the sensor to collect measurements at different horizontal and vertical angles while the pencil case remained stationary during each scan.

Each motor was connected to its own A4988 motor driver.

I learned that the STEP pin controlled how many steps the motor took, while the DIR pin determined which direction the motor rotated.

### Final pin configurations

| Component | Arduino pin | Function |
|---|---|---|
| Bottom motor STEP | 2 | Horizontal rotation |
| Bottom motor DIR | 5 | Horizontal direction |
| Upper motor STEP | 13 | Vertical rotation |
| Upper motor DIR | 12 | Vertical direction |
| Infrared sensor | A0 | Distance measurements |

## Troubleshooting our second motor

One of the most frustrating parts of this project was getting both motors to function simultaneously.

When we first tested our motors, the motor with the platform attached to it spun, but the other motor didn't move at all.

We asked Mr. Raus for assistance in figuring out why our second motor wasn't functioning. I flipped the second A4988 chip around and rewired the connections to correspond with its new orientation.

After spending a considerable amount of time rewiring everything, we tested the motors again.

Nothing happened.

At this point, I was wondering whether we should just replace the motor entirely. However, Dr. Dzula suggested that we try replacing the A4988 motor driver first.

We replaced the second A4988, tested our circuit again, and finally got both motors to spin.

I had spent so much time checking whether the wires were connected correctly that I hadn't really considered the possibility that the chip itself was faulty.

### Our wiring

<img width="2276" height="1280" alt="9881797638706_ pic" src="https://github.com/user-attachments/assets/f046ccc8-b9d0-42a4-a19c-449e1b62df07" />

*Our Arduino connected to two A4988 motor drivers, two stepper motors, and an external 12V power supply.*

### Testing the motors individually

Later, when testing the assembled scanner, I noticed that the bottom motor was squirming around while the upper motor only moved slightly.

I wanted to determine whether each motor was responding to the correct section of the code.

The following diagnostic program tested the motors individually by moving each motor forward, pausing, and returning it to its starting position.

<details>
<summary>Arduino Code — Individual Motor Test</summary>

```cpp
void setup() {
  pinMode(2, OUTPUT);
  pinMode(5, OUTPUT);
  pinMode(13, OUTPUT);
  pinMode(12, OUTPUT);
}

void moveMotor(int pin, int steps) {
  for (int i = 0; i < steps; i++) {
    digitalWrite(pin, HIGH);
    delay(5);
    digitalWrite(pin, LOW);
    delay(5);
  }
}

void loop() {

  // Test bottom motor
  digitalWrite(5, HIGH);
  moveMotor(2, 10);
  delay(2000);

  digitalWrite(5, LOW);
  moveMotor(2, 10);
  delay(2000);

  // Test upper motor
  digitalWrite(12, HIGH);
  moveMotor(13, 10);
  delay(2000);

  digitalWrite(12, LOW);
  moveMotor(13, 10);
  delay(2000);
}
```

</details>

I learned that ten full motor steps only corresponded to approximately 18° of rotation with our motor settings. This helped explain why the upper motor's movement appeared relatively small.

I was more concerned about the movement of the entire base because any displacement of the scanner could affect the accuracy of our measurements.

## Incorporating the distance sensor

For this project, we used an infrared distance sensor instead of the ultrasonic distance sensor I had used for my 2D scanner.

The infrared sensor had three wires.

| Wire | Connection | Function |
|---|---|---|
| Red | 5V | Power |
| Black | GND | Ground |
| White | A0 | Analog output |

I initially struggled with something as simple as figuring out where to connect the sensor. The wires had loose ends, and several of the breadboard holes I wanted to use were already occupied.

I had to understand which holes on the breadboard were electrically connected so I could use other available holes within the same connected rows.

I referenced the following tutorials to understand how analog inputs worked and how to retrieve measurements from the sensor.

- [How To Mechatronics — Arduino Analog Inputs](https://howtomechatronics.com/tutorials/arduino/analog-inputs/)
- [Arduino — Analog Read Serial](https://docs.arduino.cc/built-in-examples/basics/AnalogReadSerial/)
- [Arduino — analogRead()](https://docs.arduino.cc/language-reference/en/functions/analog-io/analogRead/)

### Converting analog readings into distances

Initially, the sensor returned raw analog readings through the following line of code.

```cpp
int reading = analogRead(A0);
```

The problem was that a numerical reading of 260, for example, didn't tell me how far away my pencil case was.

The Arduino was measuring the output voltage of the infrared sensor and converting it into a numerical value between 0 and 1023.

I wanted the program to directly output distances in centimeters, so I incorporated the following approximate conversion.

```cpp
float getDistance() {

  int reading = analogRead(A0);

  if (reading <= 20) return -1;

  float distance = 4800.0 / (reading - 20);

  if (distance < 10 || distance > 80) {
    return -1;
  }

  return distance;
}
```

For example, if the analog reading was 260:

```text
Distance = 4800 / (260 - 20)
         = 4800 / 240
         = 20 cm
```

I also incorporated a condition that returned `-1` whenever a measurement fell outside the selected range of 10–80 cm.

This made it easier to identify and remove invalid measurements when organizing the data in Python.

One limitation of this conversion was that it was an approximation. Calibrating the sensor against known distances would have helped me determine how accurately the equation represented our particular sensor.

## Programming the scanner

Once we got both motors working and connected the distance sensor, I focused more on understanding and adapting the Arduino code to coordinate all three components.

I don't have much coding experience, so I followed tutorial examples and used AI to help me write and interpret sections of the code. I wanted to keep the program simple enough that I could understand what each function was doing and make changes myself.

The scanner needed to perform the following actions.

1. Wait for a command from the computer.
2. Tilt the sensor downward.
3. Record a distance measurement.
4. Rotate the bottom motor horizontally.
5. Continue recording measurements across the object.
6. Return the bottom motor to its starting position.
7. Tilt the upper motor upward.
8. Repeat the process until the scan was complete.
9. Return both motors to their starting positions.

The part that took me the longest to understand was coordinating the two motors using nested `for` loops.

The outer loop controlled the vertical tilt, while the inner loop controlled the horizontal rotation. This allowed the scanner to complete an entire horizontal row of measurements before changing its vertical angle.

### Calculating the rotation angles

Our motor settings corresponded to approximately 1.8° per full step.

```text
360° / 200 steps = 1.8° per step
```

I used this relationship to calculate how many steps were required for different scanning angles.

| Rotation | Motor steps |
|---|---:|
| 1.8° | 1 |
| 3.6° | 2 |
| 5.4° | 3 |
| 9° | 5 |
| 18° | 10 |
| 45° | 25 |
| 75.6° | 42 |
| 90° | 50 |
| 180° | 100 |

Understanding this relationship made it much easier for me to modify the scanning range.

## Adjusting the scanning configurations

My pencil case was approximately 20 cm long, 15 cm tall, and 5 cm wide.

Since it was standing directly in front of the scanner, I realized that I didn't need the sensor to rotate through an entire semicircle.

I changed the scanning configurations several times while figuring out which settings would best capture the pencil case.

### Configuration 1 — 180° rotation

My initial version rotated the bottom motor through 180°, recording a measurement every 9°.

```cpp
for (int i = 0; i <= 20; i++) {

  delay(200);

  Serial.print(i * 9);
  Serial.print(",");
  Serial.print(tilt);
  Serial.print(",");
  Serial.println(getDistance());

  if (i < 20) moveMotor(2, 5);
}

digitalWrite(5, LOW);
moveMotor(2, 100);
```

This configuration recorded 21 horizontal measurements at each vertical angle.

However, 180° covered considerably more space than my pencil case occupied. Many of the measurements could end up detecting the surrounding environment.

### Configuration 2 — 90° rotation

I reduced the scanning range to a quarter circle.

```cpp
for (int i = 0; i <= 10; i++) {

  delay(200);

  Serial.print(i * 9);
  Serial.print(",");
  Serial.print(tilt);
  Serial.print(",");
  Serial.println(getDistance());

  if (i < 10) moveMotor(2, 5);
}

digitalWrite(5, LOW);
moveMotor(2, 50);
```

I also needed to change the number of steps the motor took when returning to its starting position.

If I had left the return movement at 100 steps, the motor would have rotated backward twice as far as it had moved forward.

### Configuration 3 — Approximately 75° rotation

After looking at the position of my pencil case relative to the scanner, I decided that approximately 75° would be sufficient.

However, 75° wasn't evenly divisible by 1.8°.

```text
75 / 1.8 = 41.67 steps

42 × 1.8 = 75.6°
```

I therefore used 42 steps and decreased the interval between measurements to three motor steps, or 5.4°.

```cpp
for (int i = 0; i <= 14; i++) {

  delay(200);

  Serial.print(i * 5.4);
  Serial.print(",");
  Serial.print(tilt);
  Serial.print(",");
  Serial.println(getDistance());

  if (i < 14) moveMotor(2, 3);
}

digitalWrite(5, LOW);
moveMotor(2, 42);
```

Although I had decreased the total scanning angle, I could collect more measurements across the pencil case by decreasing the interval between individual readings.

### Increasing the resolution

I also explored a finer scanning configuration that collected measurements at intervals of 3.6°, corresponding to two motor steps.

This configuration adjusted the vertical scanning range from −18° to 18°.

```cpp
for (int t = -10; t <= 10; t += 2) {

  float tilt = t * 1.8;

  for (int p = 0; p <= 42; p += 2) {

    float rotation = p * 1.8;

    delay(200);

    Serial.print(rotation);
    Serial.print(",");
    Serial.print(tilt);
    Serial.print(",");
    Serial.println(getDistance());

    if (p < 42) moveMotor(2, 2);
  }

  // Return horizontally and adjust tilt
  // before beginning the next row.
}
```

### Comparison of scanning configurations

| Configuration | Horizontal range | Horizontal interval | Vertical range | Vertical interval | Maximum readings |
|---|---|---|---|---|---:|
| 1 | 180° | 9° | −9° to 45° | 9° | 147 |
| 2 | 90° | 9° | −9° to 45° | 9° | 77 |
| 3 | 75.6° | 5.4° | −9° to 45° | 9° | 105 |
| Finer configuration | 75.6° | 3.6° | −18° to 18° | 3.6° | 242 |

These numbers represent the maximum number of measurements each configuration could collect before removing invalid readings.

## Complete Arduino scanning code

The following version combines the different configurations into one program so that they can be selected through Serial Monitor. During the project, I originally changed the settings by editing the code separately.

| Command | Configuration |
|---|---|
| `a` | 180° |
| `b` | 90° |
| `s` | 75.6° |
| `c` | 75.6° with smaller intervals |

<details>
<summary>Click to view the complete Arduino code</summary>

```cpp
const int panStep = 2;
const int panDir = 5;
const int tiltStep = 13;
const int tiltDir = 12;

void setup() {

  Serial.begin(9600);

  pinMode(panStep, OUTPUT);
  pinMode(panDir, OUTPUT);
  pinMode(tiltStep, OUTPUT);
  pinMode(tiltDir, OUTPUT);
}

void moveMotor(int pin, int steps) {

  for (int i = 0; i < steps; i++) {

    digitalWrite(pin, HIGH);
    delay(5);

    digitalWrite(pin, LOW);
    delay(5);
  }
}

float getDistance() {

  int reading = analogRead(A0);

  if (reading <= 20) return -1;

  float distance = 4800.0 / (reading - 20);

  if (distance < 10 || distance > 80) {
    return -1;
  }

  return distance;
}

void loop() {

  if (!Serial.available()) return;

  char mode = Serial.read();

  int width = 42;
  int stride = 3;
  int down = 5;
  int up = 25;
  int rise = 5;

  if (mode == 'a') {
    width = 100;
    stride = 5;
  }

  else if (mode == 'b') {
    width = 50;
    stride = 5;
  }

  else if (mode == 'c') {
    stride = 2;
    down = 10;
    up = 10;
    rise = 2;
  }

  else if (mode != 's') {
    return;
  }

  Serial.println("Rotation,Tilt,Distance");

  // Tilt sensor downward
  digitalWrite(tiltDir, LOW);
  moveMotor(tiltStep, down);

  // Vertical scanning loop
  for (int t = -down; t <= up; t += rise) {

    digitalWrite(panDir, HIGH);

    // Horizontal scanning loop
    for (int p = 0; p <= width; p += stride) {

      delay(200);

      Serial.print(p * 1.8, 1);
      Serial.print(",");
      Serial.print(t * 1.8, 1);
      Serial.print(",");
      Serial.println(getDistance());

      if (p < width) {
        moveMotor(panStep, stride);
      }
    }

    // Return to starting position
    digitalWrite(panDir, LOW);
    moveMotor(panStep, width);

    // Tilt sensor upward
    if (t < up) {
      digitalWrite(tiltDir, HIGH);
      moveMotor(tiltStep, rise);
    }
  }

  // Return sensor to horizontal
  digitalWrite(tiltDir, LOW);
  moveMotor(tiltStep, up);

  Serial.println("Scan complete");
}
```

</details>

## Conducting the scans

Before I could actually run the scanner, I encountered several problems uploading my Arduino code.

Although the Arduino IDE indicated that my sketch had successfully compiled, I received the following error.

```text
Sketch uses 4296 bytes (13%) of program storage space.

Error: programmer is not responding
Warning: attempt 1 of 10: not in sync: resp=0x00
```

I initially thought something was wrong with the code. However, I learned that compiling and uploading were two separate processes. A program could compile successfully while the computer was still unable to communicate with the Arduino.

I referenced [Arduino's upload troubleshooting guide](https://support.arduino.cc/hc/en-us/articles/4401874331410--Error-avrdude-when-uploading) to understand the error and check the board and port configurations.

Once I was able to upload the program, I opened Serial Monitor, selected 9600 baud, and sent the lowercase letter `s` to initiate a scan.

I placed my pencil case upright in front of the scanner.

I conducted five separate scans from different perspectives, repositioning the pencil case between scans to capture surfaces that were difficult to access from a single angle.

This was necessary because the infrared sensor could only measure the surfaces directly facing it. Scanning the front of the pencil case wouldn't provide information about its back or sides.

https://github.com/user-attachments/assets/d7920c08-6f00-4520-8817-97241a8088e9

*One of the five scans I conducted. The bottom motor controls horizontal rotation while the upper motor adjusts the angle of the infrared distance sensor.*

## Retrieving and organizing the numerical data

The Arduino communicated with my computer through Serial Monitor.

I used the following line to establish serial communication.

```cpp
Serial.begin(9600);
```

I organized the output into three columns.

| Column | Meaning | Unit |
|---|---|---|
| Rotation | Horizontal angle | Degrees |
| Tilt | Vertical angle | Degrees |
| Distance | Estimated distance from sensor | Centimeters |

The measurements were formatted as comma-separated values so they could be transferred into Python.

Here is an example of the numerical format I worked with.

```csv
Rotation,Tilt,Distance
0.00,-18,-1.00
3.60,-18,-1.00
7.20,-18,23.45
10.80,-18,21.32
14.40,-18,19.87
18.00,-18,18.54
21.60,-18,17.92
25.20,-18,17.43
28.80,-18,17.12
32.40,-18,16.89
36.00,-18,16.75
39.60,-18,16.81
43.20,-18,17.04
46.80,-18,17.56
50.40,-18,18.21
54.00,-18,19.43
57.60,-18,20.98
```

The first two measurements were flagged as invalid. The remaining measurements represented points at the same vertical angle.

I realized that even though I had three columns of data, I couldn't simply use them as my X, Y, and Z coordinates. Two of the columns represented angles, while only one represented a distance.

This was where the software portion of the project became considerably more complicated.

## Learning to use Python and Matplotlib

I had previously used Excel to graph two-dimensional data, but I had never created a three-dimensional graph.

Mr. Raus recommended that I use Matplotlib to visualize my measurements.

I followed the instructions in the [Matplotlib installation guide](https://matplotlib.org/stable/install/index.html) and used the [Matplotlib 3D scatter plot tutorial](https://matplotlib.org/stable/gallery/mplot3d/scatter3d.html) as the basis for my Python program.

### Setting up Python

I used Python and IDLE on my Mac.

I installed Matplotlib through Terminal using:

```bash
python3 -m pip install matplotlib
```

I then opened IDLE and entered:

```python
import matplotlib.pyplot as plt
```

The following message appeared.

```text
Matplotlib is building the font cache;
this may take a moment.
```

I thought something had gone wrong because nothing appeared on my screen for a while. Eventually, the Python prompt returned, and I was able to continue.

I opened a new Python file through **File → New File**, saved it as a `.py` file, and ran it using **Run → Run Module**.

### My first 3D scatter plot

Before attempting to graph hundreds of measurements, I wanted to make sure I could successfully create a 3D graph.

I adapted the Matplotlib tutorial to plot five simple points.

```python
import matplotlib.pyplot as plt

x = [1, 2, 3, 4, 5]
y = [2, 4, 1, 5, 3]
z = [3, 1, 5, 2, 4]

fig = plt.figure()
ax = fig.add_subplot(projection="3d")

ax.scatter(x, y, z)

plt.show()
```

When the graph appeared, I could rotate it using my mouse and view the points from different perspectives.

Although it was only five dots, this was the first time I had successfully created a three-dimensional visualization in Python.

## Converting measurements into XYZ coordinates

The next step was figuring out how to convert the Arduino measurements into coordinates that Matplotlib could plot.

Each measurement contained three pieces of information.

- Horizontal rotation angle
- Vertical tilt angle
- Distance from the sensor

I needed to use trigonometry to determine the horizontal, forward, and vertical components of each measurement.

I used the following equations.

$$
X = d\cos(\phi)\sin(\theta)
$$

$$
Y = d\cos(\phi)\cos(\theta)
$$

$$
Z = d\sin(\phi)
$$

Where:

- $d$ represents the measured distance.
- $\theta$ represents the horizontal rotation angle.
- $\phi$ represents the vertical tilt angle.

I found it easier to understand these equations by breaking the calculation into two parts.

First, I used the vertical tilt angle to determine how much of the measured distance extended horizontally and how much extended vertically.

I then used the horizontal rotation angle to split the remaining horizontal distance into X and Y components.

For example, if the sensor measured an object 20 cm away at a rotation of 0° and a tilt of 30°:

```text
Horizontal distance = 20 × cos(30°)
                    = 17.32 cm

X = 17.32 × sin(0°) = 0 cm

Y = 17.32 × cos(0°) = 17.32 cm

Z = 20 × sin(30°) = 10 cm
```

The corresponding coordinate would be approximately `(0, 17.32, 10)`.

Python's trigonometric functions use radians, so I also had to convert the angles from degrees into radians.

```python
rotation = math.radians(rotation)
tilt = math.radians(tilt)

horizontal = distance * math.cos(tilt)

x = horizontal * math.sin(rotation)
y = horizontal * math.cos(rotation)
z = distance * math.sin(tilt)
```

I referenced [Python's mathematical functions documentation](https://docs.python.org/3/library/math.html) to understand these functions.

## Processing the data in Python

After conducting five scans, I had several sets of numerical measurements that needed to be organized.

Manually calculating coordinates for every individual measurement would have taken an incredibly long time. I used ChatGPT to help me organize the numerical data and interpret the Python code needed to automate these calculations.

The program needed to:

1. Read each line of data.
2. Separate the three values at the commas.
3. Convert the values into numbers.
4. Remove invalid distance measurements.
5. Convert angles into radians.
6. Calculate the XYZ coordinates.
7. Store and graph the resulting points.

I learned that the `split()` function could separate individual values within a line, while `float()` converted the text into numerical values that Python could use in calculations.

For example:

```python
rotation, tilt, distance = map(float, line.split(","))
```

This allowed me to process entire sets of measurements without manually entering every individual coordinate into separate lists.

<details>
<summary>Python Code — Processing Individual Arduino Scans</summary>

```python
import math
import matplotlib.pyplot as plt

# Paste Serial Monitor readings here

data = """
Rotation,Tilt,Distance
0.00,-18,-1.00
3.60,-18,-1.00
7.20,-18,23.45
10.80,-18,21.32
14.40,-18,19.87
18.00,-18,18.54
21.60,-18,17.92
25.20,-18,17.43
28.80,-18,17.12
32.40,-18,16.89
36.00,-18,16.75
39.60,-18,16.81
43.20,-18,17.04
46.80,-18,17.56
50.40,-18,18.21
54.00,-18,19.43
57.60,-18,20.98
"""

x = []
y = []
z = []

for line in data.splitlines():

    try:
        rotation, tilt, distance = map(
            float, line.split(",")
        )

    except ValueError:
        continue

    # Remove invalid measurements
    if distance < 10 or distance > 80:
        continue

    # Convert degrees into radians
    rotation = math.radians(rotation)
    tilt = math.radians(tilt)

    # Calculate coordinates
    horizontal = distance * math.cos(tilt)

    x.append(horizontal * math.sin(rotation))
    y.append(horizontal * math.cos(rotation))
    z.append(distance * math.sin(tilt))

# Create 3D scatter plot
fig = plt.figure(figsize=(10, 7))

ax = fig.add_subplot(projection="3d")

ax.scatter(
    x, y, z,
    c=z,
    cmap="viridis",
    s=17,
    alpha=0.85
)

ax.set_xlabel("Horizontal Position (cm)")
ax.set_ylabel("Forward Position (cm)")
ax.set_zlabel("Height (cm)")

ax.set_title(f"3D Scan ({len(x)} points)")

plt.show()
```

</details>

When I initially experimented with plotting a single horizontal sweep, the resulting graph only displayed one row of points.

Even though I could rotate the graph in three dimensions, I still needed measurements from different vertical angles to capture the height of the pencil case.

Combining measurements from different perspectives introduced another complication. Since I repositioned the pencil case between scans, each set of measurements had its own orientation relative to the sensor. These coordinates needed to be aligned within a common coordinate system to accurately represent the entire object.

## 3D Pencil Case Model (658)

My pencil case had the following approximate dimensions.

| Dimension | Measurement |
|---|---:|
| Length | 20 cm |
| Width | 5 cm |
| Height | 15 cm |

I conducted five scans from different perspectives to capture as much of the pencil case as possible. I used AI to help me organize the numerical measurements and understand how different sets of coordinates could be represented within a single three-dimensional graph.

My final visualization contained 658 points.

Each point represented a position in three-dimensional space, with its color corresponding to its vertical position.

### Matplotlib configurations

| Setting | Value | Purpose |
|---|---|---|
| Figure size | `(10, 7)` | Controls the size of the graph |
| Projection | `3d` | Creates three-dimensional axes |
| Color map | `viridis` | Differentiates points by height |
| Point size | `17` | Controls the size of individual dots |
| Transparency | `0.85` | Makes overlapping points easier to see |
| Aspect ratio | `(20, 5, 15)` | Reflects the approximate proportions of the pencil case |
| Elevation | `16°` | Controls the initial vertical viewing angle |
| Azimuth | `-70°` | Controls the initial horizontal viewing angle |

I used the following plotting configuration for the organized XYZ coordinates.

<details>
<summary>Python Code — Final 3D Visualization</summary>

```python
import matplotlib.pyplot as plt

# x, y and z contain the organized coordinates

fig = plt.figure(figsize=(10, 7))

ax = fig.add_subplot(projection="3d")

ax.scatter(
    x, y, z,
    c=z,
    cmap="viridis",
    s=17,
    alpha=0.85
)

ax.set_xlabel("Length (cm)")
ax.set_ylabel("Width (cm)")
ax.set_zlabel("Height (cm)")

ax.set_title(f"3D Pencil Case Model ({len(x)})")

ax.set_box_aspect((20, 5, 15))

ax.view_init(elev=16, azim=-70)

plt.show()
```

</details>

### Final visualization

[Screen Recording 2026-12-18 at 16.24.16.zip](https://github.com/user-attachments/files/36576060/Screen.Recording.2026-12-18.at.16.24.16.zip)

*3D Pencil Case Model (658) — A three-dimensional visualization of my pencil case using Python and Matplotlib.*

The resulting visualization captured the overall rectangular shape and approximate proportions of my pencil case.

Being able to rotate the graph made it much easier to understand the relationship between its length, width, and height. From certain perspectives, the pencil case appeared almost completely flat. Rotating the model revealed its depth.

Some areas were more densely populated than others, and the edges weren't perfectly straight. Smaller features, such as the button and horizontal seam on the front of my pencil case, were also difficult to distinguish.

## Limitations and possible improvements

One of the biggest limitations of our scanner was its resolution.

For example, at a distance of approximately 20 cm, a horizontal scanning interval of 5.4° corresponds to roughly 1.9 cm between neighboring measurements near the center of a flat surface.

```text
20 × tan(5.4°) ≈ 1.89 cm
```

This meant that smaller features on my pencil case could easily fall between measurements.

There were also several other factors that could have affected our accuracy.

### Movement of the scanner

The bottom motor and scanner base moved slightly during operation. Since the coordinate calculations assumed that the scanner remained in a fixed position, even small movements could affect the placement of individual points.

### Accuracy of the distance sensor

The equation used to convert analog readings into centimeters was approximate. The material, angle, and distance of the surface being scanned could also affect the infrared sensor's readings.

### Alignment between scans

Since I repositioned the pencil case between scans, the measurements from different perspectives needed to be aligned. Even a small difference in the orientation of the pencil case could affect how closely the individual scans matched.

### Background measurements

When the sensor rotated beyond the edges of the pencil case, it could detect objects in the surrounding environment. This made it difficult to distinguish certain background measurements from measurements of the pencil case itself.

If I were to continue working on this project, I would secure the scanner to a stable base and calibrate the infrared sensor using objects placed at known distances.

I would also scan a flat surface several times using the same configuration and compare the resulting point clouds. This would help me determine how consistently the scanner reproduced the same measurements before attempting to capture a more complicated object.

Another improvement would be to use Python's PySerial library to retrieve measurements directly from the Arduino instead of manually copying measurements from Serial Monitor.

## Groupwork and classroom community

I started this project independently and joined Michelle approximately halfway through because there were no barrel jack converters left.

Michelle completed most of the hardware assembly and wrote the initial motor-testing code before we incorporated the distance sensor. I helped troubleshoot the second motor, rewired the second A4988 driver, worked on adapting the scanning configurations, and focused on understanding the Python visualization process.

We also received assistance from several people in our classroom throughout the project.

- **Ayaan and Patrick** — We looked at their scanner for inspiration when figuring out how to position and attach our motors.
- **Mr. Raus** — We asked him for assistance when our second motor wasn't functioning. He also recommended that I use Matplotlib to visualize the three-dimensional data.
- **Dr. Dzula** — He suggested replacing the A4988 driver after my attempt at rewiring the circuit had failed.

Joining Michelle allowed us to combine our progress and troubleshoot one scanner together. I contributed what I had learned from my individual 2D scanner and helped connect the motor movements to the numerical measurements we needed for the visualization.

Looking at other groups' builds was particularly helpful because I could physically see how they had assembled components that I was struggling to understand through wiring diagrams alone.

## Resources and AI use

### Hardware tutorials and references

- [How To Mechatronics — Controlling a Stepper Motor with an A4988 Driver](https://howtomechatronics.com/tutorials/arduino/how-to-control-stepper-motor-with-a4988-driver-and-arduino/) — Wiring the motor driver and understanding STEP and DIR.
- [Pololu — A4988 Stepper Motor Driver Carrier](https://www.pololu.com/product/1182) — Driver pin configurations, power connections, and microstepping.
- [How To Mechatronics — HC-SR04 Ultrasonic Sensor](https://howtomechatronics.com/tutorials/arduino/ultrasonic-sensor-hc-sr04/) — Understanding the distance sensor used in my earlier 2D scanner.
- [How To Mechatronics — Arduino Analog Inputs](https://howtomechatronics.com/tutorials/arduino/analog-inputs/) — Understanding analog sensor readings.

### Arduino programming references

- [Arduino — Analog Read Serial](https://docs.arduino.cc/built-in-examples/basics/AnalogReadSerial/)
- [Arduino — analogRead()](https://docs.arduino.cc/language-reference/en/functions/analog-io/analogRead/)
- [Arduino — digitalWrite()](https://docs.arduino.cc/language-reference/en/functions/digital-io/digitalwrite/)
- [Arduino — Serial Communication](https://docs.arduino.cc/language-reference/en/functions/communication/serial/)
- [Arduino — Serial.read()](https://docs.arduino.cc/language-reference/en/functions/communication/serial/read/)
- [Arduino — Upload Error Troubleshooting](https://support.arduino.cc/hc/en-us/articles/4401874331410--Error-avrdude-when-uploading)

### Python and visualization references

- [Python Downloads](https://www.python.org/downloads/) — Installing Python.
- [Python IDLE Documentation](https://docs.python.org/3/library/idle.html) — Creating, saving, and running Python files.
- [Matplotlib Installation Guide](https://matplotlib.org/stable/install/index.html) — Installing the plotting library.
- [Matplotlib — 3D Scatter Plot Tutorial](https://matplotlib.org/stable/gallery/mplot3d/scatter3d.html) — Creating my initial three-dimensional scatter plot.
- [Matplotlib — 3D Scatter Documentation](https://matplotlib.org/stable/api/_as_gen/mpl_toolkits.mplot3d.axes3d.Axes3D.scatter.html) — Adjusting point size, color, and transparency.
- [Matplotlib — 3D Box Aspect Ratio](https://matplotlib.org/stable/api/_as_gen/mpl_toolkits.mplot3d.axes3d.Axes3D.set_box_aspect.html) — Adjusting the proportions of the graph.
- [Matplotlib — Viewing Angles](https://matplotlib.org/stable/api/_as_gen/mpl_toolkits.mplot3d.axes3d.Axes3D.view_init.html) — Adjusting the initial viewing perspective.
- [Matplotlib — Choosing Color Maps](https://matplotlib.org/stable/users/explain/colors/colormaps.html) — Understanding how to represent numerical values using colors.
- [Python Math Documentation](https://docs.python.org/3/library/math.html) — Converting degrees into radians and calculating trigonometric functions.
- [Python String Methods](https://docs.python.org/3/library/stdtypes.html#string-methods) — Separating comma-separated measurements.
- [PySerial Documentation](https://pyserial.readthedocs.io/en/latest/) — A possible method of automating data collection.
- [CloudCompare](https://www.cloudcompare.org/) — An additional point cloud visualization program I considered.

### AI use

I used [ChatGPT](https://chatgpt.com/) to help me write and interpret portions of my Arduino and Python code based on the tutorials I followed.

Since I have limited coding experience, I often knew what I wanted the program to accomplish but didn't know how to translate that into code. For example, I knew I wanted the scanner to rotate approximately 75°, return to its original position, and tilt upward before beginning another row. I needed help understanding how to coordinate those movements using nested loops.

I also used AI to help me adapt tutorial code to our specific Arduino pin configurations, interpret error messages, and understand how changing the number of motor steps affected the scanning angle.

For the Python portion, I used ChatGPT to help me organize numerical data from my scans and understand how to convert rotation angles, tilt angles, and distances into XYZ coordinates. I also explored example datasets and visualizations while learning how to work with three-dimensional point clouds.

I made an effort to understand the code by asking for simpler explanations, working through individual calculations, and examining how changing specific values affected the scanner's behavior.

Finally, I used ChatGPT to help me organize my project notes, reconstruct code examples, and draft this journal entry.

## Reflection

At the beginning of this project, I thought the most difficult part would be getting two motors to work together. While that did take a considerable amount of time, I ended up spending just as much time figuring out what to do with the measurements once I had them.

One of the most frustrating moments was rewiring the second motor driver only to discover that it made absolutely no difference. That experience taught me to consider whether individual components were functioning before repeatedly changing the entire circuit.

I also underestimated how complicated it would be to visualize three-dimensional data. I initially assumed that having three columns of measurements meant I could directly create a 3D scatter plot. Working through the coordinate conversions helped me understand how the physical orientation of the sensor determined where each point belonged on the graph.

By the end of the project, Michelle and I had gotten both motors working, incorporated a distance sensor, and conducted scans of my pencil case. I had also learned how to use Python and Matplotlib to organize and visualize three-dimensional coordinates.

There is still room to improve the accuracy and consistency of our scanner, particularly when combining measurements from different perspectives. However, considering that I started this project with experience creating only 2D graphs in Excel, being able to understand and interact with a three-dimensional point cloud was probably the most rewarding part of the project for me.
