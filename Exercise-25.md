## Items needed:
* Computer
* A USB to USB-C cable
* Internet connection
* Wefaa Smorphi Masterboard
## Objectives of exercise:
1.  Learn about how to use Blynk and Smorphi Masterboard together
2. Learn how to get data Blynk wirelessly
3. Learn how to control with Blynk wirelessly
<br />

Steps | Description
-- | --
1 | First, please download the Blynk app. [from here](https://blynk.io/) <br /><br /> After downloading, do create an account for Blynk<br/><br/>
2 | After creating an account, you will see some icons in the bottom left corner. To connect the master board to Blynk, press on the circle icon and then click on ‘Quickstart’<br/><br/>![](https://github.com/WefaaRobotics/Smorphi-Wiki/blob/main/Robot%20exercises%20images/25/1.png)<br/><br/>
3 | First, choose the hardware you would be using(in this case, esp32). Secondly, After establishing wifi connectivity, click on Arduino.<br/>Follow this video to understand initial setup better.<br><br/> [Blynk video tutorial](https://www.youtube.com/watch?v=Vo_lRov2MrI&list=PLFepjo7TI_AFu8UiU9y_FZM4JK8uA4Z54&index=2)<br/><br/>
4 | Now, go to Arduino. Press on Tools and click on Manage Libraries. <br /><br />![](https://github.com/WefaaRobotics/Smorphi-Wiki/blob/main/Robot%20exercises%20images/25/2.png)<br/>Search for Blynk and install the latest version.<br/>![](https://github.com/WefaaRobotics/Smorphi-Wiki/blob/main/Robot%20exercises%20images/25/3.png)<br/><br/>
5 | Now, you can go back to Blynk and enter your Wifi Credentials into Blynk. <br /><br />After that, you can copy the base code and paste it into the Arduino. Then, upload the code. Once it is uploaded, the device will be connected and you can see the uptime in Blynk.<br />![](https://github.com/WefaaRobotics/Smorphi-Wiki/blob/main/Robot%20exercises%20images/25/4.png)<br/><br/>
6 | [Learning to create Datastreams] <br /><br /> Go to Blynk, and click on Templates. Thereafter, select your Quickstart Template.<br />![](https://github.com/WefaaRobotics/Smorphi-Wiki/blob/main/Robot%20exercises%20images/25/5.png)<br/>Then, select ‘Datastreams’ and click on edit<br />![](https://github.com/WefaaRobotics/Smorphi-Wiki/blob/main/Robot%20exercises%20images/25/6.png)<br/>Now select ‘New datastream’.<br />![](https://github.com/WefaaRobotics/Smorphi-Wiki/blob/main/Robot%20exercises%20images/25/7.png)<br/><br/>(For button/switch datastream)<br/>Change Data Type to Integer. For the pin number, you can assign any number you want, but for this exercise we use V2 or V3.<br/>![](https://github.com/WefaaRobotics/Smorphi-Wiki/blob/main/Robot%20exercises%20images/25/8.png)<br/><br/>(For Gauge datastream)<br/>Change the Datastream as per instructions in the picture below.<br/>![](https://github.com/WefaaRobotics/Smorphi-Wiki/blob/main/Robot%20exercises%20images/25/9.png)<br/><br/>Follow this video to understand the above steps better.<br/>[Blynk datastream setup tutorial](https://www.youtube.com/watch?v=IQyistaqj1U&list=PLFepjo7TI_AFu8UiU9y_FZM4JK8uA4Z54)<br/><br/>
7 | [Editing Dashboard] <br /><br/>![](https://github.com/WefaaRobotics/Smorphi-Wiki/blob/main/Robot%20exercises%20images/25/10.png)<br/>Go to WebDashboard and drag and drop the gauge and button/switch widgets.<br /><br />Click on settings, then choose the ‘Datastream’ that was created in the above steps. <br />![](https://github.com/WefaaRobotics/Smorphi-Wiki/blob/main/Robot%20exercises%20images/25/11.png)<br/><br/>
8 | [Activity] <br /><br /> For this exercise, you need to make use of the temperature sensor and the master board led. Your task now is to make Blynk show the temperature and once it is above a certain threshold temperature, the led can be toggled on. <br /><br />Other than this, think of other scenarios where a temperature sensor will be important and how the master board could react to different temperatures. <br /><br />For this exercise, the following pins are used on the masterboard.<br/><br/>Led pin = 2 <br />Button pin = 10 <br /><br />**Make sure the arduino "Tools" settings are as as follows**:<br/>* Make sure the flash frequency is in 40MHz<br/>* CPU Frequency is in 240MHz<br/>* The flash mode in “QOUT”<br/>* Flash Size is in 4MB<br/>* Partition Scheme is in Default 4MB with spiffs (1.2MB APP/1.5MB SPIFFS)<br/><br/>![](https://github.com/WefaaRobotics/Smorphi-Wiki/blob/main/Robot%20exercises%20images/25/12.png)<br/><br/> Once you are done, you can compare your solutions [here](https://github.com/WefaaRobotics/Smorphi/blob/main/exercise/exercise_25/blynk_setup/blynk_setup.ino)<br /><br />




