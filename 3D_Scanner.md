# 3D Scanner

## Getting Started

Over the past four weeks, Michelle and I worked on building a 3D scanner using an Arduino Uno, two stepper motors, and an infrared distance sensor. We used my pencil case as the object to scan.

I had previously built a [2D scanner](https://github.com/elainelu123457-bit/ElaineLu/blob/main/spinning_2D_scanner.md) independently, so I was already somewhat familiar with controlling a stepper motor, collecting distance measurements through Arduino, and graphing numerical data in Excel. However, I had never worked with two stepper motors simultaneously or created a 3D visualization in Python.

## Building My Initial Circuit

I initially worked independently. Since the stepper motors we were using for this project required different drivers from the ones I had previously worked with, I followed the [A4988 Stepper Motor Tutorial by How To Mechatronics](https://howtomechatronics.com/tutorials/arduino/how-to-control-stepper-motor-with-a4988-driver-and-arduino/) and referenced the [Pololu A4988 wiring diagram](https://www.pololu.com/product/1182).

### Materials

- Arduino Uno
- Breadboard
- Two stepper motors
- Two A4988 stepper motor drivers
- Infrared distance sensor
- Jumper wires
- 12V power adapter
- Barrel jack converter
- Motor mounting attachments
- USB cable

I started by placing the A4988 driver across the center gap of my breadboard. Following the wiring diagram, I connected the STEP and DIR pins to Arduino digital pins 2 and 3, respectively. I connected VDD and GND to the Arduino's 5V and ground pins, connected RESET and SLEEP together, and left MS1, MS2, and MS3 disconnected for full-step operation.

Since the stepper motor had a female connector, I used male-to-male jumper wires to connect it to the breadboard.

One thing I learned from the tutorial was how the Arduino, motor driver, and external power supply worked together. The Arduino sends signals that determine how many steps the motor takes and in which direction it rotates. The A4988 controls the current supplied to the motor using an external power supply.

I was about halfway through building my circuit when I found out that there were no barrel jack converters left. Although I already had a 12V power adapter, I couldn't connect it to my breadboard without the converter.

I ended up taking apart my circuit and joining Michelle, who had already started assembling her scanner.

**Previous progress entries**

- [Initial Circuit Assembly](https://github.com/elainelu123457-bit/ElaineLu/blob/main/distance_sensor.md)
- [December 4 Progress Update](https://github.com/elainelu123457-bit/ElaineLu/blob/5b7c04298e7a81003eeabb48b5593f96a7f62a3d/scanner_project_update.md)

## Working with Michelle

After I joined Michelle, we continued working on her existing build. Michelle did most of the hardware assembly and wrote the initial Arduino code we used to test the motors before incorporating the distance sensor.

We also looked at Ayaan and Patrick's build for inspiration when figuring out how to arrange the two motors. During the assembly process, we discovered that we had been using the wrong attachment.

Our scanner consisted of two motors positioned so that the bottom motor controlled horizontal rotation and the upper motor controlled vertical tilt. The distance sensor was attached to the upper assembly.

This arrangement allowed the sensor to move across the pencil case horizontally and vertically while the pencil case remained stationary.

Each motor required its own A4988 driver so that the Arduino could control the two motors independently.

### Wiring Configuration

| Component | Function | Arduino Pin |
|---|---|---|
| Bottom motor | STEP | 2 |
| Bottom motor | DIR | 5 |
| Upper motor | STEP | 13 |
| Upper motor | DIR | 12 |
| Infrared distance sensor | Signal | A0 |

The STEP pin receives pulses that determine how many steps the motor takes, while the DIR pin determines which direction it rotates.

## Getting Both Motors to Work

One of the most time-consuming parts of this project was getting the second motor to function.

When we first tested the motors, the motor with the platform attached to it rotated, but the second motor didn't move at all. Since one motor was already functioning, we initially suspected that something was wrong with the wiring of the second motor.

We asked Mr. Raus for help figuring out what was wrong. I ended up flipping the second A4988 chip around and rewiring all of its connections to correspond with its new orientation.

After I finished rewiring everything, we tested the motors again. Nothing changed.

At this point, I was considering replacing the second motor entirely. However, Dr. Dzula suggested that there might be something wrong with the A4988 driver itself.

We replaced the second A4988 driver and finally got both motors spinning.

I had spent quite a bit of time figuring out which wires needed to be moved, especially since the breadboard was already crowded with wires from both motors. It was frustrating that rewiring the entire second driver had made no difference.

I had been so focused on whether the wires were connected correctly that I hadn't considered whether the chip itself was functioning.

### Hardware Resources

- [How to Use a Breadboard – SparkFun](https://learn.sparkfun.com/tutorials/how-to-use-a-breadboard/why-use-breadboards)
- [A4988 Stepper Motor Wiring and Programming Tutorial](https://howtomechatronics.com/tutorials/arduino/how-to-control-stepper-motor-with-a4988-driver-and-arduino/)
- [A4988 Driver Specifications and Pinout – Pololu](https://www.pololu.com/product/1182)
- [28BYJ-48 Stepper Motor Tutorial – Previous Scanner](https://www.makerguides.com/28byj-48-stepper-motor-arduino-tutorial/)

## Incorporating the Infrared Distance Sensor

Once both motors were functioning, we moved on to adding the distance sensor.

For my previous 2D scanner, I had used an HC-SR04 ultrasonic distance sensor, which measures the time it takes for a sound wave to travel to an object and return. For this project, we used an infrared distance sensor that produced an analog signal.

The infrared sensor had three wires.

| Wire | Connection | Purpose |
|---|---|---|
| Red | 5V | Power |
| Black | GND | Ground |
| White | A0 | Analog signal |

One difficulty I encountered was that the ends of the sensor wires were loose, and many of the breadboard holes I originally wanted to use were already occupied.

I wasn't sure whether I could connect the wires to different holes without interfering with the existing motor connections. I had to figure out which available holes were electrically connected to the appropriate power and ground connections.

### Reading the Distance Sensor

I started with the following line of code, which follows the structure of Arduino's [Analog Read Serial example](https://docs.arduino.cc/built-in-examples/basics/AnalogReadSerial/).

```cpp
int reading = analogRead(A0);
```

However, the resulting numbers represented the analog output of the sensor. I wanted to know how far away my pencil case was in centimeters.

With assistance from ChatGPT, I incorporated an approximate distance conversion into the Arduino program.

```cpp
float getDistance() {
  int reading = analogRead(A0);

  if (reading <= 20) return -1;

  float distance = 4800.0 / (reading - 20);

  if (distance < 10 || distance > 80)
    return -1;

  return distance;
}
```

The equation used was:

$$
d = \frac{4800}{R-20}
$$

Where $R$ represents the analog reading and $d$ represents the estimated distance in centimeters.

For example, if the analog reading were 260:

$$
d = \frac{4800}{260-20} = 20\text{ cm}
$$

The program also returned -1 whenever a measurement fell outside the selected range of 10–80 cm. This made it easier to exclude invalid measurements when processing the numerical data.

One limitation was that I hadn't independently calibrated the equation for our specific sensor. This could have affected the accuracy of our distance measurements.

### Distance Sensor Resources

- [Arduino Analog Inputs Tutorial](https://howtomechatronics.com/tutorials/arduino/analog-inputs/)
- [Arduino Analog Read Serial Example](https://docs.arduino.cc/built-in-examples/basics/AnalogReadSerial/)
- [Arduino analogRead Documentation](https://docs.arduino.cc/language-reference/en/functions/analog-io/analogRead/)
- [Infrared Distance Sensor Tutorial](https://www.makerguides.com/sharp-gp2y0a21yk0f-ir-distance-sensor-arduino-tutorial/)
- [HC-SR04 Ultrasonic Sensor Tutorial](https://howtomechatronics.com/tutorials/arduino/ultrasonic-sensor-hc-sr04/)

## Programming the Scanner

After we incorporated the distance sensor, I focused more on the software portion of the project.

I used Michelle's initial motor testing code and the programming examples from the A4988 tutorial as starting points. I also received assistance from ChatGPT when combining the motor controls with the distance sensor readings.

I don't have much experience writing code independently, so I made sure to understand what each section of the program did before changing any of the values.

### Controlling the Motors

One function that appeared throughout the different versions of my code was `moveMotor()`.

```cpp
void moveMotor(int pin, int steps) {
  for (int i = 0; i < steps; i++) {
    digitalWrite(pin, HIGH);
    delay(5);
    digitalWrite(pin, LOW);
    delay(5);
  }
}
```

The function takes two inputs. The first identifies the motor's STEP pin, and the second determines how many steps the motor takes.

For example:

```cpp
moveMotor(2, 5);
```

This instructs the bottom motor to move five steps.

Since we were using a step angle of 1.8 degrees in our calculations, five steps corresponded to 9 degrees of rotation.

$$
5 \times 1.8^\circ = 9^\circ
$$

Changing the number of steps changes the total rotation, while changing the delay between pulses affects how quickly the motor completes that rotation.

Understanding this function was particularly helpful when I started adjusting the scanning range.

### Testing the Motors Individually

I used a separate diagnostic program to confirm which motor was responding to each section of the code.

The program moved one motor ten steps, paused, and returned it to its starting position before repeating the process with the other motor.

<details>
<summary>Motor Testing Code</summary>

```cpp
void setup() {
  pinMode(2, OUTPUT);
  pinMode(5, OUTPUT);
  pinMode(13, OUTPUT);
  pinMode(12, OUTPUT);

  delay(2000);

  digitalWrite(5, HIGH);
  moveMotor(2, 10);
  delay(2000);

  digitalWrite(5, LOW);
  moveMotor(2, 10);
  delay(3000);

  digitalWrite(12, HIGH);
  moveMotor(13, 10);
  delay(2000);

  digitalWrite(12, LOW);
  moveMotor(13, 10);
}

void moveMotor(int pin, int steps) {
  for (int i = 0; i < steps; i++) {
    digitalWrite(pin, HIGH);
    delay(10);
    digitalWrite(pin, LOW);
    delay(10);
  }
}

void loop() {
}
```

</details>

During testing, I noticed that the bottom motor was squirming around on the carpet while the upper motor moved slightly.

I initially wasn't sure whether the upper motor was moving enough. However, after looking back at the code, I realized that ten steps only corresponded to approximately 18 degrees of rotation.

The movement of the bottom assembly was more concerning because it could change the position of the entire scanner and affect subsequent measurements.

## Conducting Multiple Scans

We used my pencil case as the object to scan. It was approximately 20 cm long, 15 cm tall, and 5 cm wide.

Before conducting the scans, I encountered an issue uploading the Arduino code. Arduino IDE displayed the following error.

```text
Sketch uses 4296 bytes (13%) of program storage space.

Error: programmer is not responding
Warning: attempt 1 of 10: not in sync: resp=0x00
```

I was initially confused because Arduino IDE had already displayed how much storage space the program used. I assumed this meant the code had successfully uploaded.

After referencing the [Arduino upload troubleshooting guide](https://support.arduino.cc/hc/en-us/articles/4401874331410--Error-avrdude-when-uploading), I learned that compiling and uploading a program were separate processes. The code could compile successfully even if my computer was unable to communicate with the Arduino.

I checked the selected board, port, and USB connection.

Once I was able to upload the program, I opened Serial Monitor and used the following settings.

| Setting | Configuration |
|---|---|
| Board | Arduino Uno |
| Baud rate | 9600 |
| Line ending | No Line Ending |
| Start command | s |
| Measurement delay | 200 ms |
| Motor pulse delay | 5 ms |
| Distance unit | Centimeters |
| Angle unit | Degrees |

The following condition allowed me to initiate each scan manually by entering the lowercase letter `s` into Serial Monitor.

```cpp
if (Serial.read() != 's') return;
```

This allowed me to reposition the pencil case between scans without having to upload the program again.

Throughout the scanning process, I experimented with different horizontal scanning ranges and increments.

### Configuration 1 – 180 Degrees

The first configuration covered 180 degrees horizontally, taking a measurement every 9 degrees.

| Setting | Value |
|---|---|
| Horizontal range | 0° to 180° |
| Vertical range | -9° to 45° |
| Horizontal increment | 9° |
| Vertical increment | 9° |
| Horizontal positions | 21 |
| Vertical positions | 7 |
| Possible measurements | 147 |

<details>
<summary>180-Degree Scanning Code</summary>

```cpp
void setup() {
  Serial.begin(9600);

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

float getDistance() {
  int reading = analogRead(A0);

  if (reading <= 20) return -1;

  float distance = 4800.0 / (reading - 20);

  if (distance < 10 || distance > 80)
    return -1;

  return distance;
}

void loop() {
  if (Serial.read() != 's') return;

  Serial.println("Rotation,Tilt,Distance");

  digitalWrite(12, LOW);
  moveMotor(13, 5);

  for (int tilt = -9; tilt <= 45; tilt += 9) {

    digitalWrite(5, HIGH);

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

    if (tilt < 45) {
      digitalWrite(12, HIGH);
      moveMotor(13, 5);
    }
  }

  digitalWrite(12, LOW);
  moveMotor(13, 25);

  Serial.println("Scan complete");
}
```

</details>

The program used two nested loops. The inner loop controlled horizontal rotation, while the outer loop controlled vertical tilt.

Once the sensor completed a horizontal sweep, it returned to its original horizontal position and tilted upward before beginning the next sweep.

I realized that 180 degrees covered considerably more space than my pencil case occupied. The sensor would also collect measurements of the surrounding area.

### Configuration 2 – 90 Degrees

I reduced the maximum horizontal rotation to 90 degrees while keeping the increments at 9 degrees.

| Setting | Value |
|---|---|
| Horizontal range | 0° to 90° |
| Vertical range | -9° to 45° |
| Horizontal increment | 9° |
| Vertical increment | 9° |
| Horizontal positions | 11 |
| Vertical positions | 7 |
| Possible measurements | 77 |

I kept the setup and distance measurement functions the same and modified the horizontal scanning loop.

```cpp
for (int angle = 0; angle <= 90; angle += 9) {
  delay(200);

  Serial.print(angle);
  Serial.print(",");
  Serial.print(tilt);
  Serial.print(",");
  Serial.println(getDistance());

  if (angle < 90) moveMotor(2, 5);
}

digitalWrite(5, LOW);
moveMotor(2, 50);
```

I also needed to reduce the return movement from 100 steps to 50 steps.

$$
90^\circ \div 1.8^\circ = 50
$$

If I had only changed the maximum scanning angle, the motor would have rotated 90 degrees forward and 180 degrees backward. Each subsequent horizontal sweep would have started in a different position.

### Configuration 3 – 75.6 Degrees

After looking at the position of my pencil case relative to the scanner, I decided that approximately 75 degrees would be sufficient.

However, 75 degrees was not evenly divisible by the motor's step angle.

$$
75^\circ \div 1.8^\circ = 41.67
$$

The closest whole number of steps was 42.

$$
42 \times 1.8^\circ = 75.6^\circ
$$

I also decreased the number of steps between horizontal measurements from five to three.

$$
3 \times 1.8^\circ = 5.4^\circ
$$

| Setting | Value |
|---|---|
| Horizontal range | 0° to 75.6° |
| Vertical range | -9° to 45° |
| Horizontal increment | 5.4° |
| Vertical increment | 9° |
| Horizontal positions | 15 |
| Vertical positions | 7 |
| Possible measurements | 105 |

<details>
<summary>Complete 75.6-Degree Scanning Code</summary>

```cpp
void setup() {
  Serial.begin(9600);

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
  if (Serial.read() != 's') return;

  Serial.println("Rotation,Tilt,Distance");

  digitalWrite(12, LOW);
  moveMotor(13, 5);

  for (int tilt = -9; tilt <= 45; tilt += 9) {

    digitalWrite(5, HIGH);

    for (int i = 0; i <= 14; i++) {
      delay(200);

      int reading = analogRead(A0);
      float distance = -1;

      if (reading > 20) {
        distance = 4800.0 / (reading - 20);

        if (distance < 10 || distance > 80)
          distance = -1;
      }

      Serial.print(i * 5.4);
      Serial.print(",");
      Serial.print(tilt);
      Serial.print(",");
      Serial.println(distance);

      if (i < 14) moveMotor(2, 3);
    }

    digitalWrite(5, LOW);
    moveMotor(2, 42);

    if (tilt < 45) {
      digitalWrite(12, HIGH);
      moveMotor(13, 5);
    }
  }

  digitalWrite(12, LOW);
  moveMotor(13, 25);

  Serial.println("Scan complete");
}
```

</details>

The motor completed 14 horizontal movements but collected 15 measurements because it also recorded a measurement at its starting position.

$$
(14+1)\times7=105
$$

Although I decreased the horizontal scanning range from 90 degrees to 75.6 degrees, I increased the number of possible measurements from 77 to 105 by reducing the distance between measurements.

### Comparing the Scanning Configurations

| Horizontal Range | Horizontal Increment | Vertical Increment | Possible Measurements |
|---|---|---|---|
| 180° | 9° | 9° | 147 |
| 90° | 9° | 9° | 77 |
| 75.6° | 5.4° | 9° | 105 |

I also explored a higher-resolution configuration using 3.6-degree increments along both axes and a vertical range of -18 degrees to 18 degrees.

This configuration would allow for 22 horizontal positions and 11 vertical positions, producing 242 possible measurements.

The totals represent the number of readings each configuration was programmed to attempt before excluding invalid measurements.

### Video of Our Scanner in Action

The following video shows one of our scans. The bottom motor controls horizontal rotation while the upper motor changes the angle of the infrared sensor.

<!-- VISUAL 1: INSERT VIDEO OF PHYSICAL SCAN HERE -->

### Arduino Software Resources

- [Arduino For Loop Tutorial](https://docs.arduino.cc/built-in-examples/control-structures/ForLoopIteration/)
- [Arduino digitalWrite()](https://docs.arduino.cc/language-reference/en/functions/digital-io/digitalwrite/)
- [Arduino pinMode()](https://docs.arduino.cc/language-reference/en/functions/digital-io/pinMode/)
- [Arduino delay()](https://docs.arduino.cc/language-reference/en/functions/time/delay/)
- [Arduino Serial.read()](https://docs.arduino.cc/language-reference/en/functions/communication/serial/read/)
- [Arduino Serial.print()](https://docs.arduino.cc/language-reference/en/functions/communication/serial/print/)
- [Arduino Serial Monitor Tutorial](https://docs.arduino.cc/software/ide-v2/tutorials/ide-v2-serial-monitor)
- [Arduino Upload Troubleshooting](https://support.arduino.cc/hc/en-us/articles/4401874331410--Error-avrdude-when-uploading)

## Learning to Use Matplotlib

Once we had gotten the scanner moving, I needed to figure out how to visualize the numerical data.

For my previous 2D scanner, I had used Excel to create a scatter plot. I wasn't sure how to create a similar graph in three dimensions and initially considered using CloudCompare.

Mr. Raus recommended that I use Matplotlib, a Python library that allows users to create graphs and visualizations.

I had never used Matplotlib before, so I started by installing the library and learning how to run a Python program through IDLE.

I entered the following command into the IDLE Shell to check whether Matplotlib had been installed successfully.

```python
import matplotlib.pyplot as plt
```

I received the following message.

```text
Matplotlib is building the font cache;
this may take a moment.
```

I initially thought something had gone wrong because nothing else appeared. After waiting for the Python prompt to reappear, I opened a new file and saved it as `scanner.py`.

I then followed the [Matplotlib 3D Scatter Plot Tutorial](https://matplotlib.org/stable/gallery/mplot3d/scatter3d.html).

The tutorial used randomly generated coordinates. I started with a simpler example containing five sets of coordinates so I could check whether I understood how the graph worked.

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

I selected **Run → Run Module**, and a window containing five blue points appeared. I could click and drag the graph to examine the points from different perspectives.

This was the first time I had successfully created a 3D graph in Python.

### Python Setup Resources

- [Python for macOS](https://www.python.org/downloads/macos/)
- [Matplotlib Installation Guide](https://matplotlib.org/stable/users/installing/index.html)
- [Python IDLE Documentation](https://docs.python.org/3/library/idle.html)
- [Matplotlib Quick Start Guide](https://matplotlib.org/stable/users/explain/quick_start.html)
- [Matplotlib 3D Scatter Plot Tutorial](https://matplotlib.org/stable/gallery/mplot3d/scatter3d.html)

## Converting Measurements into XYZ Coordinates

Once I knew how to create a 3D scatter plot, I needed to figure out how to organize the measurements from Arduino.

Each measurement consisted of three values.

| Variable | Unit | Description |
|---|---|---|
| Rotation | Degrees | Horizontal direction of the sensor |
| Tilt | Degrees | Vertical direction of the sensor |
| Distance | Centimeters | Estimated distance to the surface |

I initially thought that since Arduino already produced three numerical values for each measurement, I could directly use them as my X, Y, and Z coordinates.

However, two of those values represented angles, while only one represented a distance. I needed to convert them into distances along three perpendicular axes.

The Matplotlib tutorial explained how to plot XYZ coordinates, but it didn't explain how to obtain those coordinates from the scanner. I received assistance from ChatGPT with this portion of the project.

The conversion involved the following trigonometric equations.

$$
x=d\cos(\phi)\sin(\theta)
$$

$$
y=d\cos(\phi)\cos(\theta)
$$

$$
z=d\sin(\phi)
$$

Where:

- $d$ represents the measured distance.
- $\theta$ represents horizontal rotation.
- $\phi$ represents vertical tilt.

I found it easier to understand the calculations when I broke them into two parts. The vertical angle determines the height and the remaining horizontal distance. The horizontal angle then determines how that remaining distance is divided between the X and Y axes.

For example, if the sensor measured a distance of 20 cm at a horizontal angle of 0 degrees and a vertical angle of 30 degrees:

$$
x=20\cos(30^\circ)\sin(0^\circ)=0
$$

$$
y=20\cos(30^\circ)\cos(0^\circ)=17.32
$$

$$
z=20\sin(30^\circ)=10
$$

The resulting coordinate would be approximately (0, 17.32, 10).

Working through an example helped me understand what the Python program was calculating.

I also learned that Python's trigonometric functions use radians. Since the Arduino recorded angles in degrees, they needed to be converted before performing the calculations.

```python
a = math.radians(rotation)
b = math.radians(tilt)
```

## Organizing the Numerical Data

I used AI to help organize the numerical data and automate the coordinate conversions. Manually calculating three coordinates for every individual measurement would have taken a considerable amount of time.

The Python program separated each row at the commas, converted the measurements into numerical values, excluded invalid readings, and calculated the XYZ coordinates.

One section of the code that I found particularly useful was:

```python
rotation, tilt, distance = map(float, line.split(","))
```

The `split()` function separated the three values within each row, while `float()` converted them into numbers that Python could use in mathematical calculations.

The following condition excluded invalid distance measurements.

```python
if distance < 10 or distance > 80:
    continue
```

This prevented invalid readings from appearing as points on the graph.

<details>
<summary>Python Data Processing Code</summary>

```python
import matplotlib.pyplot as plt
import math

data = """

Paste Arduino measurements here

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

    if distance < 10 or distance > 80:
        continue

    a = math.radians(rotation)
    b = math.radians(tilt)

    x.append(distance * math.cos(b) * math.sin(a))
    y.append(distance * math.cos(b) * math.cos(a))
    z.append(distance * math.sin(b))

fig = plt.figure()
ax = fig.add_subplot(projection="3d")

ax.scatter(x, y, z, c=z, cmap="viridis")

ax.set_xlabel("X (cm)")
ax.set_ylabel("Y (cm)")
ax.set_zlabel("Z (cm)")

plt.show()
```

</details>

### Data Processing Resources

- [Python String Methods](https://docs.python.org/3/library/stdtypes.html#string-methods)
- [Python Built-in Functions](https://docs.python.org/3/library/functions.html)
- [Python Lists and Data Structures](https://docs.python.org/3/tutorial/datastructures.html)
- [Python Mathematical Functions](https://docs.python.org/3/library/math.html)
- [Python Trigonometric Functions](https://docs.python.org/3/library/math.html#trigonometric-functions)
- [Python Errors and Exception Handling](https://docs.python.org/3/tutorial/errors.html)
- [Spherical Coordinates – Wolfram MathWorld](https://mathworld.wolfram.com/SphericalCoordinates.html)

## Creating a Complete Pencil Case Model

One limitation of our scanner was that it could only measure surfaces visible from its current position. Even if the sensor moved horizontally and vertically across the entire pencil case, it couldn't measure the back of the case from the front.

I explored how measurements from multiple perspectives could be combined into a complete point cloud.

A point cloud is a collection of individual coordinates that represent the surfaces of an object in three-dimensional space.

I used the approximate dimensions and appearance of my pencil case to create a separate reference model with AI assistance.

| Dimension | Measurement |
|---|---|
| Length | 20 cm |
| Width | 5 cm |
| Height | 15 cm |

[Reference Image of My Pencil Case](https://down-ph.img.susercontent.com/file/sg-11134202-822yh-mhxhz8ia6xaeff)

The first model was too rounded and didn't resemble my pencil case. I provided feedback on the shape and dimensions so that the model more closely resembled a rectangular prism with slightly rounded edges.

I also considered the horizontal indentation across the front of the pencil case and the fastening button. However, I decided to keep these details subtle because it would have been difficult for our scanner to capture such small features accurately.

### Organizing the 658 Coordinates

The initial rectangular model consisted of 21 positions along the length, seven along the width, and nine along the height.

$$
21\times7\times9=1323
$$

Excluding the interior coordinates left the points along the exterior surfaces.

$$
19\times5\times7=665
$$

$$
1323-665=658
$$

I retained the 658 coordinates when adjusting the proportions of the model.

With AI assistance, I organized a reference dataset representing multiple scanning perspectives, incorporating variations in point spacing, overlapping measurements, and small alignment errors. This allowed me to visualize how a complete reconstruction of my pencil case could appear.

The 658-point dataset was generated for this reference model. I was unable to independently reconstruct all six surfaces from our physical scans.

## Configuring the 3D Visualization

Once the coordinates were organized, I experimented with several Matplotlib settings to make the shape of my pencil case easier to interpret.

### Figure Size

```python
fig = plt.figure(figsize=(10, 7))
```

This increased the size of the graph and made it easier to examine individual measurements.

### Point Size, Color, and Transparency

```python
ax.scatter(
    x, y, z,
    c=z,
    cmap="viridis",
    s=17,
    alpha=0.85
)
```

The color of each point corresponded to its vertical position. This made it easier to distinguish the top and bottom of the pencil case when rotating the graph.

The transparency also allowed some of the points behind the front surface to remain visible.

### Axis Proportions

```python
ax.set_box_aspect((20, 5, 15))
```

I found this setting particularly important because my pencil case was considerably narrower than it was tall or long. Displaying all three axes with the same physical length could distort its appearance.

### Viewing Angle

```python
ax.view_init(16, -70)
```

This allowed me to view the front, side, and part of the top of the pencil case simultaneously.

### Final Python Configurations

| Parameter | Value |
|---|---|
| Programming language | Python |
| Development environment | IDLE |
| Visualization library | Matplotlib |
| Mathematical library | math |
| Projection | 3D |
| Figure size | 10 × 7 inches |
| Color map | Viridis |
| Color variable | Z coordinate |
| Point size | 17 |
| Transparency | 0.85 |
| Axis proportions | 20:5:15 |
| Elevation | 16° |
| Azimuth | -70° |
| Total coordinates | 658 |

<details>
<summary>Final Python Visualization Code</summary>

```python
import matplotlib.pyplot as plt

# The complete file contains 658 XYZ coordinates.

x, y, z = zip(*points)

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

ax.set_title("3D Pencil Case Model (658)")

ax.set_box_aspect((20, 5, 15))

ax.view_init(16, -70)

plt.show()
```

</details>

### Final 3D Pencil Case Model

<!-- VISUAL 2: INSERT SCREENSHOT OF FINAL 3D MODEL HERE -->

### Rotating the 3D Model

One feature I particularly liked about Matplotlib was that I could rotate the graph and examine the same set of coordinates from different perspectives.

<!-- VISUAL 3: INSERT SCREEN RECORDING OF ROTATING THE 3D MODEL HERE -->

### Visualization Resources

- [Matplotlib 3D Scatter Plot Example](https://matplotlib.org/stable/gallery/mplot3d/scatter3d.html)
- [Matplotlib 3D Plotting Toolkit](https://matplotlib.org/stable/api/toolkits/mplot3d.html)
- [Creating a Figure](https://matplotlib.org/stable/api/_as_gen/matplotlib.pyplot.figure.html)
- [3D Scatter Plot Parameters](https://matplotlib.org/stable/api/_as_gen/mpl_toolkits.mplot3d.axes3d.Axes3D.scatter.html)
- [Choosing Color Maps](https://matplotlib.org/stable/users/explain/colors/colormaps.html)
- [Adjusting Axis Proportions](https://matplotlib.org/stable/api/_as_gen/mpl_toolkits.mplot3d.axes3d.Axes3D.set_box_aspect.html)
- [Adjusting Viewing Angles](https://matplotlib.org/stable/api/_as_gen/mpl_toolkits.mplot3d.axes3d.Axes3D.view_init.html)
- [Saving Figures](https://matplotlib.org/stable/api/_as_gen/matplotlib.pyplot.savefig.html)
- [CloudCompare Point Cloud Alignment](https://www.cloudcompare.org/doc/wiki/index.php/Align)

## Groupwork

Michelle and I worked together throughout the assembly and testing process, although we focused on different parts of the project.

Michelle completed most of the hardware assembly and wrote the initial Arduino code we used to test the stepper motors before incorporating the distance sensor.

I helped troubleshoot the second motor, flipped and rewired the second A4988 driver, and worked on incorporating the infrared distance sensor. I focused more on adjusting the scanning configurations, organizing numerical data, and working with Python and Matplotlib.

Although Michelle completed more of the hardware, I still needed to understand how she had wired the circuit. For example, when changing the Arduino code, I needed to know which STEP and DIR pins corresponded to each motor. Otherwise, I could have accidentally tilted the sensor when I wanted it to rotate horizontally.

## Classroom Community

Several people helped Michelle and me at different stages of this project.

We looked at Ayaan and Patrick's scanner for inspiration when figuring out how to arrange our two motors. Seeing another group's physical build was particularly helpful because I had difficulty visualizing how the motors would fit together from wiring diagrams alone.

We asked Mr. Raus for assistance when our second motor failed to respond. After I flipped the second A4988 chip and rewired the connections without any improvement, Dr. Dzula suggested replacing the driver itself.

Mr. Raus also recommended Matplotlib when I was figuring out how to visualize the numerical data in three dimensions. Since I had only used Excel for my previous scanner, I wouldn't have known where to start with the visualization portion of this project without his suggestion.

I found that asking different people for assistance was particularly helpful when we had already attempted to solve a problem ourselves. For example, I probably would have continued checking the wiring or replaced the entire motor if Dr. Dzula hadn't suggested changing the driver.

## AI Use

I used [ChatGPT](https://chatgpt.com/) primarily to help me adapt existing code to our scanner, troubleshoot programming errors, and organize numerical data.

For the Arduino portion, I provided our pin assignments, existing motor code, and desired scanning angles. ChatGPT helped combine the motor controls with the distance sensor readings and modify the scanning increments and return movements.

For the Python portion, I followed the Matplotlib tutorial recommended by Mr. Raus. I used ChatGPT to help me understand the coordinate conversions, automate the calculations, and organize the numerical values into a format that Matplotlib could process.

I also used ChatGPT to generate the separate 658-point reference dataset based on the dimensions and appearance of my pencil case. I provided feedback on the proportions, shape, and distribution of the points.

Since I don't have much experience coding independently, I frequently asked for simpler versions of the code and explanations of individual functions. I made sure I understood how changing specific values would affect the physical movement of the scanner or the appearance of the graph.

I also used ChatGPT to help organize my project notes and explain the different versions of the code in this journal.

## Reflection

I initially underestimated how difficult it would be to transition from a 2D scanner to a 3D scanner. I had already worked with a stepper motor and a distance sensor, so I thought incorporating a second motor would be relatively straightforward.

Getting our second motor to function took considerably longer than I expected. Even after both motors were spinning, we still had to figure out how to coordinate their movements, interpret the sensor readings, and convert the measurements into something I could visualize.

One thing I found particularly interesting was how directly the angular increments affected the amount of detail the scanner could capture.

At a distance of 20 cm, a horizontal increment of 5.4 degrees corresponds to approximately 1.9 cm between measurements near the center of a flat surface.

$$
20\tan(5.4^\circ)\approx1.89\text{ cm}
$$

A vertical increment of 9 degrees corresponds to approximately 3.2 cm.

$$
20\tan(9^\circ)\approx3.17\text{ cm}
$$

This means that smaller features, such as the fastening button on my pencil case, could fall entirely between measurements. Even if the infrared sensor measured every distance accurately, the spacing between measurements would still limit the amount of detail the scanner could capture.

I also realized that increasing the number of measurements wouldn't necessarily improve the model if the scanner itself was moving around or the distance conversion was inaccurate.

If I had more time, I would:

- Secure the bottom motor to prevent the entire scanner from shifting.
- Calibrate the infrared distance sensor using known distances measured with a ruler.
- Reduce the angular increments to increase the scanning resolution.
- Repeat the same scan several times to determine how consistent the measurements are.
- Collect additional measurements from different physical perspectives.
- Learn how to align multiple point clouds in CloudCompare.
- Compare the dimensions of the reconstructed model with the actual dimensions of my pencil case.

By the end of this project, Michelle and I had gotten both motors functioning, incorporated an infrared distance sensor, and conducted multiple scans. I had also learned how to use Matplotlib, interpret three-dimensional coordinates, and modify existing code to accommodate different scanning configurations.

Although I still wouldn't be able to write the entire program independently from scratch, I am considerably more comfortable reading Arduino and Python code, identifying which sections control specific functions, and making modifications based on what I observe.
