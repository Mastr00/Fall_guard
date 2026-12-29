# Fall Guard

A fall detector prototype that sends an alert over LoRaWAN, built as a student project in electronics and wireless communication.

<img src="https://raw.githubusercontent.com/Mastr00/Mastr00/main/images/fall-guard.jpg" width="360" alt="The Fall Guard electronic board in its case">

Anyone can have a serious fall in an isolated place, whether it is an elderly person in a bathtub or a hiker on a mountain. The idea is to detect the fall and quickly alert the emergency services and the person's relatives.

[See the presentation](https://www.canva.com/design/DAGEGtVhnBw/0-vhrQnHjY428aMI4KPUaQ/view)

## How it works

1. The accelerometer on the board provides the acceleration on three axes.
2. The ESP32-C3 computes the magnitude of the vector, `sqrt(ax² + ay² + az²)`. At rest it is close to 1 g, and in free fall it drops towards 0.
3. Below **0.4**, the firmware prints `Fall detect` and sends a LoRaWAN message on port 3.
4. [TagoIO](https://tago.io) receives the message and handles the notification.

After an alert, the firmware waits about 35 seconds before it reads new values.

## Hardware

- A board with an ESP32-C3, a RAK3172 LoRaWAN module and an accelerometer
- A LoRaWAN gateway in range (EU868 band)

| Signal | ESP32-C3 GPIO |
| --- | --- |
| UART RX, from the RAK3172 | 20 |
| UART TX, to the RAK3172 | 21 |
| RAK3172 enable | 10 |
| LED | 4 |
| Button | 9 |

## Getting started

1. Install the [Arduino IDE](https://www.arduino.cc/en/software) and the [Arduino-ESP32](https://github.com/espressif/arduino-esp32) board package.
2. Copy `fall_guard.ino` into its own folder named `fall_guard`. `RF210_accelerometre.ino` is an identical copy, and the Arduino IDE cannot compile both in the same folder.
3. Register your own ABP device on your LoRaWAN network, then set `devAddr`, `nwkkey` and `appskey` at the top of the sketch. Do not reuse the values in this repository, and do not publish yours.
4. Select an ESP32-C3 board and upload the sketch.
5. Open the serial monitor at 115200 baud. It shows the acceleration magnitude, then `Fall detect` when a fall is detected.

The sketch reads the accelerometer through the `ATC+ACC_READ` command, so the firmware on the RAK3172 must support it.

## Current limits

- The message only signals that a fall happened. The code in this repository does not send a GPS position.
- Detection relies on a single threshold. The firmware does not check whether the person gets back up.

## Credits

The code is based on the work of Fabien Ferrero ([@FabienFerrero](https://github.com/FabienFerrero)). The original sketch is credited to m1nhle and mtnguyen. We added the acceleration magnitude and the fall detection.
