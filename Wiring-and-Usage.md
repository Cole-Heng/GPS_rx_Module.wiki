# Wiring
## 2x16 LCD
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
