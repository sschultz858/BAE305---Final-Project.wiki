# BAE305 Final Project - Autonomous Safety System: Determining Various Limitations of lidar Sensors
Lindsey Campbell, John Mann, Samantha Schultz, Ben Shacklett

## Summary
With an increasing popularity in autonomous machines (cars, drones, lawnmowers, vacuums, etc. …), it is crucial for us as engineers to understand how the safety systems of this technology work. Sensors act as the eyes and ears for the machines, so knowing the limitations and primary functions of the most common sensors has a lot of utility when designing such systems.

We set out to test the limitations and accuracy of a lidar sensor. As a simplified explanation: the lidar spins constantly, emitting a laser (invisible to the human eye) which is reflected off surfaces and received by a light-sensitive portion of the sensor. Depending on coding, a map will be generated of the room, consisting of small dots that represent the different points that were received. In our code, there were 360 data points collected with each rotation, one for each degree. Thus, there were 360 points displayed, each with a distance assigned to it for each rotation of the sensor.

We tested the sensor in varying conditions (low light, bright light, mist) and with varying target materials (dummy standard for autonomous vehicle safety systems: heavy plastic, aluminum foil, a mirror). All different target materials were tested in bright light conditions. The sensor had extremely accurate readings for all variances, typically within .03 meters of the true distance, with spotty exceptions for the aluminum foil and mirror. The foil had an error of more than .03 meters at times, while the mirror had errors roughly 2 times the true distance.

Overall, the system was accurate, never indicating a clear danger zone when there was something within 1.5 meters. Exceptions to the accuracy were erratic at best, and uncommon. A lidar sensor will perform well as long as the targets aren’t extremely reflective and are level with the laser.

## Design
### Materials:
- RaspberryPi
  - Model: RaspberryPi4
- Computer monitor 
- Lidar device driver
- Lidar
  - Model: RPLIDAR A1M8
- Keyboard and Mouse
- Cables/wires
- Trolley

### Setting Up the RaspberryPi:
Plug the RaspberryPi into power and connect it to the monitor, mouse and keyboard using an HDMI cable and USB cables respectively. Once the RaspberryPi is booted up, let it check for any updates it may need and install those accordingly. Once the RaspberryPi is up to date, open the IDLE programming tool on the Pi. The code provided can be copied and pasted or manually typed to change how or what the lidar will output. At this stage, the lidar device driver can be plugged into the RaspberryPi using the micro USB cable. Once the driver is plugged in, the power light should be displayed on the driver. From here, the lidar’s ribbon connection can be used to connect the lidar to its driver. Once the lidar is connected, it will automatically start running. However, no data will be gathered or output until a program is run on the RaspberryPi. From here, all connection in the wiring schematic should be complete. The program which was either typed or pasted into the IDLE on the Raspberry Pi can now be run and the lidar will gather the desired data and output it to the monitor. The final construction is seen below:
<img src="https://github.com/sschultz858/BAE305---Final-Project/blob/65f1dc3365f63e79cacdeb90b3f4db1a5a9544e7/BAE305_ProjectCircuitDrawing.png" width="1200">


### Assembling Test Dummy/Target:
During the assembly process of the test dummy there are some important things to note. This test was designed to model an adult human in a seated position. For this specific test a human sized/shaped test dummy was used.

<img src="https://github.com/sschultz858/BAE305---Final-Project/blob/65f1dc3365f63e79cacdeb90b3f4db1a5a9544e7/TestDummyPic.jpg" width="300">

It was necessary to use a trolley when conducting the experiment with the test dummy (filled with water) because having it on a platform with wheels increased ease of movement significantly.

For any other desired tests personal design and research must be conducted. Some measurements to note for assembly of the test dummy: an average human torso length is approximately 19", the average height and width of a human head is approximately 8.5” and 6.5” respectively. Many materials can work to model the torso and head. It was found that the construction seen in the image above could be used to fit the criteria for these measurements. Once the desired size and shape of the test dummy is completed, different testing scenarios can be designed to recorded how the sensor reacts. For this example, scenarios such as bright light, dim light, light rain, slightly reflective clothing , and super reflective clothing were tested. Daylight and night can be tested using either outdoor conditions or indoor conditions - by turning lights on or off.

<insert time lapse video here>

Light rain is recommended to be tested indoors in a controlled environment since the equipment is not weather resistant. Light rain can be resembled by misting water droplets into the path of the laser from the lidar.

<img src="https://github.com/sschultz858/BAE305---Final-Project/blob/65f1dc3365f63e79cacdeb90b3f4db1a5a9544e7/MisterPic.jpg" width="300">

For the slightly reflective and super reflective clothing tests, items like aluminum foil and mirrors can be placed on the side of the test dummy which is facing the Lidar. Seen below are the individual target materials (aluminum foil and mirror respectively), not as they were oriented during the experiment.

<img src="https://github.com/sschultz858/BAE305---Final-Project/blob/65f1dc3365f63e79cacdeb90b3f4db1a5a9544e7/AluminumPic.jpg" width="300">

<img src="https://github.com/sschultz858/BAE305---Final-Project/blob/65f1dc3365f63e79cacdeb90b3f4db1a5a9544e7/MirrorPic.jpg" width="300">

Throughout these tests the data from the lidar can be monitored and recorded to show how the lidar reacted to the testing scenarios.

## Testing Procedures
1. Connect RaspberryPi, lidar sensor, keyboard, mouse, and monitor.
   - We did connected our RaspberryPi to the HDMI supported display screen, keyboard, mouse, and sensor.
2. Set up the physical testing site.
   - Using a tape measure, we measured three meters away from the wall and placed a 1 foot tall bucket at that distance. The Lidar sensor was placed on the bucket with the front of the sensor lying flush with the edge of the bucket, with the programmed origin perpendicular to the wall. Then using duct tape we placed a piece of tape on the floor from the front of the bucket to the previously measured portion of the wall. Again, using the tape measure and a marker, we marked the duct tape at significant values: 0.5, 1 , 1.5 , 2 , and 2.5 meters with reference to the sensor.
3. Run a control.
   - The python code was then run. A control test was conducted to test the accuracy of the sensor. The test dummy was rolled to each significant distance; the edge of the barrel was overtopping the measurement line. The calculated distance that the lidar was for angle 0 was recorded for each value into an excel file. Next, we tested the threshold of the danger distance set in our code where the program would print "stop". We began with the dummy against the wall, rolling it slowly forward until "stop" was displayed.
4. Run trials for each condition and record data.
   - The test dummy was positioned first at the 2 meter mark followed by the 1 meter mark. For each distance, the angle that had the shortest distance associated was used for 2 more trials with the same conditions. For example, if from 350 to 10, the closest distance was 1.01 meters at angle 358, angle 358 was used as reference for the following two trials. Distance values and danger detection output were recorded. The same procedure was carried out for each condition in the following order: test dummy in bright light, aluminum foil, test dummy in dim light (turned off all lights in the room with only the light from the projector present), mirror, test dummy with mist.
       - A note about the mirror: the mirror was on a hinge in the center. For testing, it was closely approximated to be perpendicular to the path of the laser.

## Design Decision Discussion
In our project, there were several variables that we chose in order to better achieve our goal or to make processes easier.

One major way that our hardware was limited was the available stock. A group from a previous semester began a project similar to ours, so the funding and equipment was provided. We were limited to using the model of sensor and RaspberryPi bought. We were also extremely limited with our time and environmental resources. The only area we could accurately predict environmental conditions was inside a somewhat small classroom (~24x24ft). Our lighting and testing range (distance and angle) were the conditions that were affected most. Access to the materials tested was heavily influenced by availability; all of our varying materials were common household items. In our code, the classroom environment demanded that we make our ranges for both distance and angle somewhat small.

With more funding and time, one could perform similar tests with a significantly more powerful sensor, increased amount of target materials and sizes, more environmental conditions (even testing outside with varying weather patterns and other factors), and wider range of both distance and angle.

## Test Results
### Control Results:
<img src="https://github.com/sschultz858/BAE305---Final-Project/blob/13f11f98bd06236f380d4a06056bf0b8c7d7de44/Control%20Test%20Results.png" width="900">

### Test Conditions:
<img src="https://github.com/sschultz858/BAE305---Final-Project/blob/13f11f98bd06236f380d4a06056bf0b8c7d7de44/Figure%202%20Conditions.png" width="900">

### Results:
<img src="https://github.com/sschultz858/BAE305---Final-Project/blob/13f11f98bd06236f380d4a06056bf0b8c7d7de44/Test%20Results.png" width="900">