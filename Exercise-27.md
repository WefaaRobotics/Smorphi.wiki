## Items needed:
* A computer
* A USB to USB-C cable
* Internet connection
* An assembled Smorphi mini /Smorphi 2 robot
* Blynk account
## Objectives of exercise:
1. Learn about Blynk
2. Learn how to control Smorphi using Blynk
<br />

Steps | Description
-- | --
1 | Firstly, go to your Blynk website and click “Quickstart Template”. <br /><br />![](https://github.com/WefaaRobotics/Smorphi-Wiki/blob/main/Robot%20exercises%20images/27/1.png)<br/><br/>
2 | Next, go to “Datastreams” and click on the “edit” button.<br />![](https://github.com/WefaaRobotics/Smorphi-Wiki/blob/main/Robot%20exercises%20images/27/2.png)<br/>Then, click on “New Datastream” and choose Virtual Pin.<br/>![](https://github.com/WefaaRobotics/Smorphi-Wiki/blob/main/Robot%20exercises%20images/27/3.png)<br/><br/>Change the virtual pin number and Data Type to string.<br/>![](https://github.com/WefaaRobotics/Smorphi-Wiki/blob/main/Robot%20exercises%20images/27/4.png)<br/><br/>
3 | Go on your phone, download the Blynk IoT app and log in.<br/><br/>
4 | After logging in, press on your quickstart device and press the wrench.<br/>![](https://github.com/WefaaRobotics/Smorphi-Wiki/blob/main/Robot%20exercises%20images/27/5.png)<br/>Drag and drop the joystick and click on it in order to go to advanced mode and click the datastream “joystick advance v3”(The virtual pin name created earlier).<br/>![](https://github.com/WefaaRobotics/Smorphi-Wiki/blob/main/Robot%20exercises%20images/27/6.png)![](https://github.com/WefaaRobotics/Smorphi-Wiki/blob/main/Robot%20exercises%20images/27/7.png)<br/><br/>
5 | [Some important things to change in Arduino]<br/><br/>**Make sure the arduino "Tools" settings are as as follows**:<br/>* Make sure the flash frequency is in 40MHz<br/>* CPU Frequency is in 240MHz<br/>* The flash mode in “QOUT”<br/>* Flash Size is in 4MB<br/>* Partition Scheme is in Default 4MB with spiffs (1.2MB APP/1.5MB SPIFFS)<br/><br/>![](https://github.com/WefaaRobotics/Smorphi-Wiki/blob/main/Robot%20exercises%20images/27/8.png)<br/><br/>
6 | [Coordinates code]<br /><br /> You can try out first and once you are done, you can compare your solutions [here](https://github.com/WefaaRobotics/Smorphi/blob/main/exercise/exercise_27/6.0__Coordinates_code_/6.0__Coordinates_code_.ino). <br /><br/>
7 | Open Arduino Serial Monitor. We can now see all the coordinates being printed on the serial monitor for the Blynk joystick. By obtaining the joystick range value, you can understand the digital values of the joystick that are transmitted when you use the joystick to rotate between 0 to 360 degrees (in 2D space). For this exercise, the joystick range has already been set.<br/><br/>
8 | [Challenge]<br/>Programme a code to control Smorphi using the Blynk joystick and reach the end. Test your knowledge of coding!!<br/><br/>![](https://github.com/WefaaRobotics/Smorphi-Wiki/blob/main/Robot%20exercises%20images/27/9.png)<br/><br/>If you struggle to figure out the code, Hint: First code out all the functions/ logic(Pseudocode), then try to compare your solution [here](https://github.com/WefaaRobotics/Smorphi/blob/main/exercise/exercise_27/9.0__Joystick_code_/9.0__Joystick_code_.ino)<br/><br/>
9 | [Second Challenge]<br/>With the Joystick code, add more functions and make Smorphi <sup> 2 </sup> change shapes.<br/><br/>You can try out first and once you are done, you can compare your solutions [here](https://github.com/WefaaRobotics/Smorphi/blob/main/exercise/exercise_27/11.0_Answer_code_/11.0_Answer_code_.ino).<br/><br/>
10 | You, can also add additional functionality of turning the robot clockwise and anticlockwise using the buttons on Blynk interface.<br/><br/>

