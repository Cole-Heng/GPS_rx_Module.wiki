# ECE387 GPS Module Midterm Project 
## Cole Hengstebeck
This project interfaces the SAM-M8Q module with an Arduino Uno. I used the [SparkFun SAM-M8Q breakout board](https://www.sparkfun.com/products/15210) to make the project easier. SparkFun has premade Arduino libraries with examples for GNSS receivers. More information on this library can be found [here](https://github.com/sparkfun/SparkFun_u-blox_GNSS_Arduino_Library) and it can be installed from the Arduino library manager. In this project I interfaced using the I2C connection on the breakout.

This project is not compiled with AVR-GCC due to many issues getting the libraries to work outside of the Arduino IDE so all source code is in an Arduino sketch file and is compiled and uploaded to the Arduino Uno using the IDE.