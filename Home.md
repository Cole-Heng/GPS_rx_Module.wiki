# ECE387 GPS Module Midterm Project 

This project interfaces the SAM-M8Q module with an Arduino Uno. I used the [SparkFun SAM-M8Q breakout board](https://www.sparkfun.com/products/15210) to make the project easier. SparkFun has premade Arduino libraries with examples for GNSS receivers. More information on this library can be found [here](https://github.com/sparkfun/SparkFun_u-blox_GNSS_Arduino_Library) and it can be installed from the Arduino library manager. In this project, I interfaced using the I2C connection on the breakout.

This project is not compiled with AVR-GCC due to many issues getting the libraries to work outside of the Arduino IDE so all source code is in an Arduino sketch file and is compiled and uploaded to the Arduino Uno using the IDE.

In this project, I test the accuracy of measuring two points 5m apart and 10m apart as well as the drift between two points when the module does not move in various environments. Please see the following pages of this wiki for replicating my work on your own and my experiment and results.

Here is an example run of my code: https://www.youtube.com/shorts/C4bBnyXEACA