# Arduino kit table

An interactive page in Spanish for learning electronics with an **Arduino UNO R3** kit: a 3D table with 36 types of parts and 47 projects with step-by-step assembly.

## What you can do

- **Explore the parts:** tap one and it lifts up, can be rotated and shows what it is, how many come in the kit and an idea to try.
- **Filter by type** or choose a part from the "Ir a una pieza" (Go to a part) list.
- **Browse projects:** with the parts each one uses, its level and how it works. They can be filtered by part.
- **Build step by step:** shows where each part and wire goes on the breadboard and which board pin it connects to. Tapping a part in the build shows its sides (+ and −).
- **Control the view:** rotate, zoom and move the camera, and turn off the animation.

## How to open it

There is nothing to install or build: open `index.html` in a browser with WebGL. An internet connection is required, because Three.js and the fonts are loaded from the internet.

You can also serve it locally:

```bash
python3 -m http.server 8000
```

and go to `http://localhost:8000`.

## LCD screen (I2C adapter)

The kit's 1602A screen comes with an I2C adapter soldered to the back, so every build connects it with 4 wires:

| Screen pin | Goes to |
|---|---|
| GND | GND (blue line on the breadboard) |
| VCC | 5V (red line on the breadboard) |
| SDA | A4 |
| SCL | A5 |

It needs no potentiometer or resistor. If it turns on but no letters are visible, slowly turn the blue screw on the adapter (contrast).

## Programs and libraries

The page shows how to build each project, but does not include the Arduino code. To program them with the Arduino IDE, these libraries are used depending on the part:

| Part | Library |
|---|---|
| DHT11 temperature and humidity sensor | `DHT sensor library` |
| Infrared receiver | `IRremote` |
| RC522 RFID reader module | `MFRC522` |
| 4x4 matrix keypad | `Keypad` |
| 1602A LCD screen | `LiquidCrystal I2C` |
| SG90 servo motor | `Servo` |
| 5 V stepper motor | `Stepper` |
| DS1302 real-time clock module | `Rtc by Makuna` |

## Kit parts

### Board and connections

| Part | Quantity |
|---|---|
| Arduino-compatible UNO R3 board | 1 |
| Blue USB cable | 1 |
| MB-102 breadboard | 1 |
| Breadboard jumper wires | 65 |
| Male-to-female jumper wires | 1 pack |
| 9 V battery adapter cable | 1 (battery not included) |
| Organizer box | 1 |
| Assorted resistors | 30 |

### Sensors

| Part | Quantity |
|---|---|
| Ball tilt switches | 5 |
| DHT11 temperature and humidity sensor | 1 |
| Water level sensor | 1 |
| Sound sensor module | 1 |
| Flame sensor module | 1 |
| Thermistor | 1 |
| Photoresistors | 3 |
| Infrared receiver | 1 |

### Lights, displays and sound

| Part | Quantity |
|---|---|
| Colored LEDs | 15: 5 red, 5 yellow and 5 green |
| Buzzers | 2: 1 active and 1 passive |
| 4-digit 7-segment display | 1 |
| 1-digit 7-segment display | 1 |
| 8x8 LED matrix | 1 (listed as «matriz de tubos», "tube matrix") |
| RGB LED module | 1 |
| 1602A LCD screen | 1 |

### Motors

| Part | Quantity |
|---|---|
| SG90 servo motor | 1 |
| 5 V stepper motor | 1 |
| ULN2003 driver module | 1 |

### Controls

| Part | Quantity |
|---|---|
| Potentiometer | 1 |
| 4x4 matrix keypad | 1 |
| Infrared remote control | 1 |
| Joystick module | 1 |

### Modules and chips

| Part | Quantity |
|---|---|
| 74HC595N integrated circuit | 1 |
| 5 V relay module | 1 |
| RC522 RFID reader module | 1 |
| RFID key fob | 1 |
| RFID card | 1 |
| DS1302 real-time clock module | 1 |

## Projects

The page shows the project names in Spanish. Besides the parts in each row, the builds use the base: Arduino-compatible UNO R3 board, Blue USB cable, MB-102 breadboard, Breadboard jumper wires.

### Easy (15)

| Project | Parts |
|---|---|
| Traffic light | Colored LEDs, Assorted resistors |
| Knight Rider lights | Colored LEDs, Assorted resistors |
| Automatic night light | Photoresistors, Assorted resistors, Colored LEDs |
| Dimmer | Potentiometer, Colored LEDs, Assorted resistors |
| Color lamp | RGB LED module, Potentiometer, Assorted resistors, Male-to-female jumper wires |
| Electronic die | 1-digit 7-segment display, Ball tilt switches, Assorted resistors |
| Motion alarm | Ball tilt switches, Buzzers |
| Fire detector | Flame sensor module, Buzzers, Colored LEDs, Assorted resistors, Male-to-female jumper wires |
| Water level alert | Water level sensor, Buzzers, Colored LEDs, Assorted resistors, Male-to-female jumper wires |
| Clap-activated light | Sound sensor module, Colored LEDs, Assorted resistors, Male-to-female jumper wires |
| Music box | Buzzers |
| Light theremin | Photoresistors, Assorted resistors, Buzzers |
| Morse code messages | Colored LEDs, Assorted resistors, Buzzers |
| Knob-controlled barrier | Potentiometer, SG90 servo motor |
| Binary counter | 74HC595N integrated circuit, Colored LEDs, Assorted resistors |

### Intermediate (20)

| Project | Parts |
|---|---|
| Traffic light with countdown | Colored LEDs, 1-digit 7-segment display, Buzzers, Assorted resistors |
| Color thermometer | Thermistor, Assorted resistors, RGB LED module, Male-to-female jumper wires |
| Mini weather station | DHT11 temperature and humidity sensor, 1602A LCD screen, Male-to-female jumper wires |
| Digital clock | DS1302 real-time clock module, 4-digit 7-segment display, 74HC595N integrated circuit, Assorted resistors, Male-to-female jumper wires |
| Stopwatch | 4-digit 7-segment display, 74HC595N integrated circuit, Joystick module, Assorted resistors, Male-to-female jumper wires |
| Remote-controlled lights | Infrared receiver, Infrared remote control, Colored LEDs, Assorted resistors |
| Parking lot barrier | Infrared receiver, Infrared remote control, SG90 servo motor |
| Automatic blind | Photoresistors, 5 V stepper motor, ULN2003 driver module, Assorted resistors, Male-to-female jumper wires |
| Noise meter | Sound sensor module, Colored LEDs, Assorted resistors, Male-to-female jumper wires |
| Reaction game | Colored LEDs, Joystick module, Buzzers, Assorted resistors, Male-to-female jumper wires |
| 16-key piano | 4x4 matrix keypad, Buzzers, Male-to-female jumper wires |
| Simon says | 4x4 matrix keypad, Colored LEDs, Buzzers, Assorted resistors, Male-to-female jumper wires |
| Light-up sign | 8x8 LED matrix, 74HC595N integrated circuit, Assorted resistors, Male-to-female jumper wires |
| Calculator | 4x4 matrix keypad, 1602A LCD screen, Male-to-female jumper wires |
| Kitchen timer | 4x4 matrix keypad, 1602A LCD screen, Buzzers, Male-to-female jumper wires |
| Card reader | RC522 RFID reader module, RFID key fob, RFID card, 1602A LCD screen, Male-to-female jumper wires |
| Joystick pointer | Joystick module, SG90 servo motor, Male-to-female jumper wires |
| Light tracker | Photoresistors, SG90 servo motor, Assorted resistors |
| Rotating photo stand | 5 V stepper motor, ULN2003 driver module, Joystick module, Male-to-female jumper wires |
| Clock with a hand | DS1302 real-time clock module, 5 V stepper motor, ULN2003 driver module, Male-to-female jumper wires |

### Advanced (12)

| Project | Parts |
|---|---|
| Alarm clock | DS1302 real-time clock module, 4-digit 7-segment display, 74HC595N integrated circuit, Buzzers, Joystick module, Assorted resistors, Male-to-female jumper wires |
| Keypad lock | 4x4 matrix keypad, SG90 servo motor, 1602A LCD screen, Buzzers, Male-to-female jumper wires |
| Card lock | RC522 RFID reader module, RFID key fob, RFID card, SG90 servo motor, Buzzers, Colored LEDs, Assorted resistors, Male-to-female jumper wires |
| Double-security safe | RC522 RFID reader module, RFID key fob, RFID card, 4x4 matrix keypad, SG90 servo motor, Buzzers, Male-to-female jumper wires |
| Attendance tracker | RC522 RFID reader module, RFID key fob, RFID card, DS1302 real-time clock module, 1602A LCD screen, Male-to-female jumper wires |
| Snake | 8x8 LED matrix, 74HC595N integrated circuit, Joystick module, Assorted resistors, Male-to-female jumper wires |
| Single-player Pong | 8x8 LED matrix, 74HC595N integrated circuit, Potentiometer, Assorted resistors, Male-to-female jumper wires |
| Pet feeder | DS1302 real-time clock module, SG90 servo motor, 1602A LCD screen, Male-to-female jumper wires |
| Thermostat | DHT11 temperature and humidity sensor, 5 V relay module, 1602A LCD screen, Buzzers, Male-to-female jumper wires |
| Alarm control panel | Flame sensor module, Water level sensor, Ball tilt switches, Sound sensor module, 1602A LCD screen, Buzzers, Male-to-female jumper wires |
| Model smart home | DHT11 temperature and humidity sensor, Photoresistors, Infrared receiver, Infrared remote control, 5 V relay module, 1602A LCD screen, Assorted resistors, Male-to-female jumper wires |
| Model elevator | 5 V stepper motor, ULN2003 driver module, Infrared receiver, Infrared remote control, 1-digit 7-segment display, Assorted resistors, Male-to-female jumper wires |

## How it is made

Everything is in `index.html`: HTML, styles and JavaScript, with [Three.js](https://threejs.org/) r128 and `OrbitControls` from a CDN. The 3D models are generated by code.

| Part | What it contains |
|---|---|
| `DATA` | Name, category, quantity and texts for each part |
| `PROY` | Projects: name, level, parts, description and how it works |
| `BIB` and `OJO` | Library and warning for each part |
| `BUILD` | 3D model of each part, in the same order as `DATA` |
| `ARM` | What is connected in each project and to which pin, in the same order as `PROY` |
| `planArm()` | Places parts and wires on the breadboard and puts together the steps |
| `MINI` and `makeBench()` | Parts and wires of the assembly bench |

## How to add a project

1. Add an entry to `PROY`: name, level (1 to 3), indexes of the parts in `DATA` (starting at 0), description and explanations separated by `|`.
2. Add its wiring to `ARM`, in the same position. For example, `dht:7 lcdi:A4,A5` connects the DHT11 to pin 7 and the screen over I2C.
3. Open the project on the page and go through the full build.
