# Rain Sensor-Based Automatic Cloth Protection System 🌧️

## Project Description
An Arduino-based automatic cloth protection system that uses a rain sensor and a servo motor to respond to rainfall.

## Components Used
- Arduino
- Rain Sensor
- Servo Motor
- Connecting Wires
- Supporting Structure

## Working Principle
1. The rain sensor detects the presence of rain.
2. It sends a digital signal to the Arduino.
3. When the sensor output is LOW (`0`), the servo motor rotates to 90°.
4. When the sensor output is HIGH (`1`), the servo motor returns to 0°.

## Pin Connections

| Component | Arduino Pin |
|---|---|
| Rain Sensor Digital Output | 7 |
| Servo Motor Signal | 6 |

## Arduino Code
The Arduino program is available in this repository:

`rain_sensor_cloth_protection.ino`

## Project Photos

### Photo 1
![Rain Protection Project 1](image1_rain_protection.jpeg)

### Photo 2
![Rain Protection Project 2](image2_rain_protection.jpeg)

### Photo 3
![Rain Protection Project 3](image3_rain_protection.jpeg)

## Credits
This project was developed with guidance from a YouTube tutorial.

Original Tutorial: https://youtu.be/DvaxnxQbVB0?si=Cj5t5igUTxiaKYTt

## Learning Outcomes
- Understanding rain sensor operation
- Interfacing sensors with Arduino
- Controlling a servo motor
- Learning basic automation using Arduino
