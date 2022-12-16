
## Items needed:
* An assembled Smorphi mini / Smorphi <sup>2</sup>
* A computer
* A USB to USB-C cable
* Internet connection
## Objectives of exercise:
1. Learn about the various features of SmorphiBlockly
2. Practice coding with SmorphiBlocky

<br />

Steps | Description
-- | --
1 | [Smorphi Initialization]<br><br />This is the first tab in SmorphiBlockly. When you click on Smorphi_Init, you will see this<br /><br />![](https://github.com/WefaaRobotics/Smorphi-Wiki/blob/main/Robot%20exercises%20images/5/1.png) <br /><br /> The code blocks in green are the various initialization you can may need to use when coding. For Smorphi related codes, you will need to use the Initialize Smorphi code block. When you put the initialization code block, the required libraries will be included. Based on what you need work with on your Smorphi, you will have to initialize the following. For eg. If you are working with sensors on Smorphi, you will need to use the Initialize_Sensors code block.<br /><br />The code blocks in blue allow us to set our variable to the sensor readings recorded on Smorphi. <br /><br />
2 | [Smorphi Variables]<br><br /> In this tab, you will see the variables that are frequently used on Smorphi. You can set values to these variables or use them for comparison. ![](https://github.com/WefaaRobotics/Smorphi-Wiki/blob/main/Robot%20exercises%20images/5/2.png) <br><br/> For eg. You want to check if the front sensor detected something, you can utilise the variable Front_IR_State to check what is the value of this variable.<br /><br />
3 | [Smorphi Actions]<br><br />In this tab, you will see code blocks that will allow the Smorphi to do certain actions. ![](https://github.com/WefaaRobotics/Smorphi-Wiki/blob/main/Robot%20exercises%20images/5/3.png) <br><br/> For eg. the Move_Forward block will allow you to move Smorphi forward. You can change the direction that Smoprhi move by clicking on the dropdown which will display the different directions. Something worth noting, the sm_resetM1 block allows Smorphi to reset its velocity.<br /><br />
4 | [Smorphi Logic]<br><br />In this tab, you will see some Boolean operators, values and a if statement. They are usually used to check for certain conditions that happen to Smorphi. ![](https://github.com/WefaaRobotics/Smorphi-Wiki/blob/main/Robot%20exercises%20images/5/4.png) <br><br/> For eg. If Front_Sensor_State == 1, Smorphi will move forward. <br /><br />
5 | [General code blocks]<br><br />The rest of the tabs contain common operations we can use for our code. You can take a look at each of them and figure how to utilise them in your code. <br /><br />
6 | [Building your first Blockly Code]<br><br />Now that you know about the various functions of SmorphiBlockly, let's try building your first Blockly code! Try making Smorphi <br>1) Move forward with speed of 8 for 5 seconds<br>2) Stop for 3 seconds <br> 3) Move left with speed of 20 for 3 seconds <br> 4) Stop for 3 seconds then repeat from step 1 again<br><br/>Once you are done, click [here](https://github.com/WefaaRobotics/Smorphi-Wiki/blob/main/Robot%20exercises%20images/5/6.1.png) to check if your solution is correct. 
7 | [Running it on Smorphi]<br><br/>The Arduino code generated from your blocky code will look like this <br><br/> ![](https://github.com/WefaaRobotics/Smorphi-Wiki/blob/main/Robot%20exercises%20images/5/6.2.png) <br><br/> You can open this on your Arduino IDE and upload to your Smorphi to see it in action!