---
title: Remote Control Packet (full_packets.ino)
---

The `full_packets.ino` sketch is designed for an Arduino-based remote control unit. It reads input from various analog and digital sources, packages the data into a 16-byte packet, and sends it over the serial port at a rate of approximately 200Hz. This allows for real-time communication with a receiving device, such as a robot or a simulation.

## Packet Structure

The 16-byte packet is structured as follows:

| Byte(s) | Description |
| :--- | :--- |
| `[0]` | **Start Byte:** `0xAA` |
| `[1-2]` | **Analog 0 (A0):** 16-bit value (little-endian) from Joystick 1, X-axis. |
| `[3-4]` | **Analog 1 (A1):** 16-bit value (little-endian) from Joystick 1, Y-axis. |
| `[5-6]` | **Analog 2 (A2):** 16-bit value (little-endian) from Joystick 2, X-axis. |
| `[7-8]` | **Analog 3 (A3):** 16-bit value (little-endian) from Joystick 2, Y-axis. |
| `[9-10]` | **Analog 4 (A4):** 16-bit value (little-endian) from Potentiometer 1. |
| `[11-12]`| **Analog 5 (A5):** 16-bit value (little-endian) from Potentiometer 2. |
| `[13]` | **Buttons (BTN):** A bitfield representing the state of 5 buttons. |
| `[14]` | **Checksum (CHK):** A checksum calculated from the sum of all analog bytes and the button bitfield. |
| `[15]` | **End Byte:** `0x55` |

### Button Bitfield

The `BTN` byte encodes the state of five buttons. Each bit corresponds to a button, and is set to `1` if the button is pressed (LOW) and `0` otherwise.

| Bit | Button |
| :-- | :--- |
| `0` | Button 1 |
| `1` | Button 2 |
| `2` | Button 3 |
| `3` | Button 4 |
| `4` | Button 5 |

## Hardware Connections

The sketch is configured to use the following pins on the Arduino:

### Analog Inputs

*   **A0:** Joystick 1, X-axis (`PIN_J1_X`)
*   **A1:** Joystick 1, Y-axis (`PIN_J1_Y`)
*   **A2:** Joystick 2, X-axis (`PIN_J2_X`)
*   **A3:** Joystick 2, Y-axis (`PIN_J2_Y`)
*   **A4:** Potentiometer 1 (`PIN_POT1`)
*   **A5:** Potentiometer 2 (`PIN_POT2`)

### Digital Inputs (Buttons)

The buttons are configured with `INPUT_PULLUP`, meaning they should be connected between the pin and ground.

*   **Pin 2:** Button 1 (`PIN_BTN1`)
*   **Pin 3:** Button 2 (`PIN_BTN2`)
*   **Pin 4:** Button 3 (`PIN_BTN3`)
*   **Pin 5:** Button 4 (`PIN_BTN4`)
*   **Pin 6:** Button 5 (`PIN_BTN5`)

## Communication

*   **Baud Rate:** 115200
*   **Send Interval:** 5ms (~200Hz)

The `loop()` function continuously reads the analog and digital inputs, calculates a checksum, and sends the 16-byte packet over the serial port. The `writeUint16LE()` helper function ensures that the 16-bit analog values are sent in little-endian format.