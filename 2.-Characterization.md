# Introduction

For this project, I wanted to test two different characteristics of the accuracy of the SAM-M8Q module. I wanted to test how accurate the distance between two points is at 5m and 10 meters and I wanted to test the drift between two readings in different environments when the module does not move. In the [datasheet](https://content.u-blox.com/sites/default/files/SAM-M8Q_DataSheet_%28UBX-16012619%29.pdf) of the module, U-blox lists the horizontal position accuracy of the chip at 2.5 meters. My tests cannot be used to verify this number directly, instead, I am looking at different characteristics of accuracy in an application scenario. However, these numbers can be affected by the horizontal position accuracy of my specific chip during different conditions.

For all of my tests, the weather outside had full cloud cover and was very gray. There was some precipitation earlier and later in the day around when I tested. The weather could affect replication of my experiments. The distance between two sets of coordinates is calculated using the Haversine formula which calculates the distance between two points on the surface of a sphere.

# 5m and 10m tests
I conducted these tests in a very wide open area of Cook Field at Miami University so as to avoid interference from large structures or trees. I marked positions 5m apart and began collecting distance data. Starting at one end, I logged a position, moved to the other end, logged the second position, and recorded the distance it calculated. I then re-ran the loop, collected the first location, moved back to the starting point, logged the second position, and recorded the distance calculated again. I repeated this for 20 total distances, all moving North-South. an image of my setup can be found below. 

![Image showing my Arduino circuit and the LCD display showing a distance of 10.20 meters](https://github.com/Cole-Heng/GPS_rx_Module/blob/main/imgs/close_up.jpg?raw=true)

![Image showing a tape meassure on the ground at 5 meters and my project setup](https://github.com/Cole-Heng/GPS_rx_Module/blob/main/imgs/distance_setup.jpg?raw=true)

From the data found in the section below, it can be seen that the accuracy at 5m seems to be worse than at 10m. The average distance is further off from expected in the 5m trials and the standard deviation of the data is higher. However, no trial in either test got the expected distance. The closest distances were 5.13m and 9.84m. The largest error from expected from each test were 9.12m and 11.95. From these trials, it could be concluded that the SAM-M8Q could be better at distinguishing bigger changes in position than small ones but more tests are needed to conclude this for certain.

# Drift tests
In these tests, I look at the distance between two points but without moving the chip at all. Ideally, the chip will return the same lat and long coordinates for each location and the distance will be 0.00m. I ran this test in three different locations, the fist being in the open in Cook Field, the second in the small courtyard of Bachelor Hall at Miami University which is completely surrounded by the building, and lastly in the green space of Miami Preserve, an arpartment complex which is spacious but has 3-story building on two sides of it. Each location and where I was is shown in the pictures below. For each test I logged both locations without moving the module and recorded the distance calculated. This was done for 20 trials in each location

![A satalite map of Cook Field](https://github.com/Cole-Heng/GPS_rx_Module/blob/main/imgs/cook_field.png?raw=true)

![A satalite map of Bachelor Hall](https://github.com/Cole-Heng/GPS_rx_Module/blob/main/imgs/bachelor_hall.png?raw=true)

![A satalite map of Miami Preserve](https://github.com/Cole-Heng/GPS_rx_Module/blob/main/imgs/miami_preserve.png?raw=true)

The Table below summarizes the results of these three trials. As I had expected, the trials in the open field had the smallest drift, averaging at 0.44m. Due to signal interference and reflection from the buildings, the drift at Bachlor Hall and Miami Preserve were both higher. However, I had expected the drift in the courtyard of Bachelor Hall to be higher due to it being a much tighter space surrounded on all sides. However the drift at Miami Preserve was noticibly higher. This could be due to a number of reasons, such as the fact that the walls have balconies and other large features that disturb the reflection of sigtnals, and may or may not hold true in future tests.

# Table of Collected Data

|Trial |Distance 5m|Distance 10m|Stationary- Cook Field|Stationary- Bachelor Hall|Stationary- Miami Preserve|
|------|-----------|------------|----------------------|-------------------------|--------------------------|
|1     |7.7        |10.2        |0                     |3.3                      |3.21                      |
|2     |5.13       |10.2        |0                     |2.34                     |0.85                      |
|3     |9.12       |9           |0                     |1.38                     |1.43                      |
|4     |5.55       |9.42        |0.78                  |1.56                     |1.83                      |
|5     |4.24       |9.76        |0                     |1.56                     |0.42                      |
|6     |5.13       |11.03       |0.65                  |0.65                     |0.85                      |
|7     |4.67       |11.62       |1.38                  |0.42                     |0                         |
|8     |5.55       |10.26       |0.42                  |0.42                     |1.56                      |
|9     |3.39       |8.16        |1.31                  |1.07                     |0                         |
|10    |5.51       |9.84        |0.65                  |0.42                     |0.78                      |
|11    |4.71       |9.33        |0.85                  |0.78                     |1.07                      |
|12    |5.55       |10.26       |0.65                  |0                        |0.42                      |
|13    |6.4        |10.62       |0                     |0.42                     |1.56                      |
|14    |4.24       |8.91        |0.65                  |1.7                      |2.6                       |
|15    |5.94       |10.26       |0                     |1.43                     |1.83                      |
|16    |4.67       |9.33        |0.65                  |0                        |1.38                      |
|17    |4.71       |10.2        |0                     |0                        |0.42                      |
|18    |4.71       |11.95       |0                     |0                        |1.38                      |
|19    |3.46       |9.78        |0.42                  |0.42                     |4.29                      |
|20    |5.13       |10.2        |0.42                  |0.42                     |0.42                      |
|------|-----------|------------|----------------------|-------------------------|--------------------------|
|Mean  |5.2755     |10.0165     |0.4415                |0.9145                   |1.315                     |
|Stdev |1.325802537|0.893516265 |0.4409711173          |0.875998528              |1.081088633               |
|Median|5.13       |10.2        |0.42                  |0.535                    |1.225                     |
|Mode  |5.13       |10.2        |0                     |0.42                     |0.42                      |
