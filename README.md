# Automatic Separatory Funnel with a Colour Sensor

A prototype that automates a separatory funnel. A colour sensor watches the liquid flowing out of the funnel, and a servo closes or opens the valve when the colour changes, so two liquids of different colours are separated without someone watching the boundary by hand.

[TODO: add when and for what it was built, and a photo or video of the setup]

## How it works

- A **TCS3200 colour sensor** measures red, green and blue intensity by switching its filters and timing the output pulses.
- At start-up, `kimpro.ino` reads the colour of the first liquid and stores it as the reference.
- In the loop it keeps measuring. While the colour stays within a tolerance of the reference (`deger = 30`), the servo holds the valve in one position and the blue LED is on.
- When the colour leaves that range, the servo turns the valve to the other position, the red LED turns on and a buzzer beeps.

## Sketches

| File | Purpose |
|---|---|
| [`version1.ino`](version1.ino) | Calibration and test: prints raw R, G, B values and a colour name (white, yellow, green, blue, red) to the serial monitor |
| [`kimpro.ino`](kimpro.ino) | Funnel controller: reference colour at start-up, then servo, LEDs and buzzer |

## Hardware

| Part | Pin |
|---|---|
| Arduino board [TODO: model] | |
| TCS3200 colour sensor | S0 8, S1 9, S2 10, S3 11, OUT 12 |
| Servo on the funnel valve | 4 |
| Blue LED | 13 |
| Red LED | 7 |
| Buzzer | 2 |

## Usage

1. Install the Arduino IDE (the `Servo` library is included).
2. Upload `version1.ino` and note the readings for your liquids to calibrate the thresholds.
3. Upload `kimpro.ino`, with the first liquid in front of the sensor when the board starts.
4. Watch the serial monitor at 9600 baud.

## Possible improvements

- Average several readings to reduce noise
- Take the reference colour on a button press instead of at power-on
- Add a light shield around the sensor so room light does not affect readings
