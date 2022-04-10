# ECE387 GPS Module Midterm Project 
## Cole Hengstebeck
This project interfaces the SAM-M8Q module with an Arduino Uno. I used the [SparkFun SAM-M8Q breakout board](https://www.sparkfun.com/products/15210) to make the project easier. SparkFun has premade Arduino libraries with examples for GNSS receivers. More information on this library can be found [here](https://github.com/sparkfun/SparkFun_u-blox_GNSS_Arduino_Library) and it can be installed from the Arduino library manager. In this project I interfaced using the I2C connection on the breakout.

This project is not compiled with AVR-GCC due to many issues getting the libraries to work outside of the Arduino IDE so all source code is in an Arduino sketch file and is compiled and uploaded to the Arduino Uno using the IDE.

## Wiring
### 2x16 LCD
| LCD Pin | Arduino Pin | Other                                          |
|---------|-------------|------------------------------------------------|
| VSS     | GND         |                                                |
| VDD     | 5V          |                                                |
| V0      |             | Output of a potentiometer between GND and 5  V |
| RS      | 8           |                                                |
| R/W     | GND         |                                                |
| E       | 9           |                                                |
| DB4     | 4           |                                                |
| DB5     | 5           |                                                |
| DB6     | 6           |                                                |
| DB7     | 7           |                                                |
| LED+    |             | 5V   through a 220ohm resistor                 |
| LED-    | GND         |                                                |

## SparkFun SAM-M8Q Breakout using I2C
| SAM-M8Q Pin | Arduino Pin |
|-------------|-------------|
| 3.3v        | 3.3V        |
| GND         | GND         |
| SDA         | SDA         |
| SCL         | SCL         |
