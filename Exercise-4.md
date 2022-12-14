## Items needed:
* An assembled Smorphi mini / Smorphi <sup> 2</sup> robot
* A computer
* A USB to USB-c cable
* Internet connection

## Objectives of exercise:
1. Download and set up SmorphiBlockly
2. Learn how to use SmorphiBlockly

<br />

Steps | Description
-- | --
1 | [Download SmorphiBlockly] <br><br /> Go to https://github.com/roarLab/Smorphi-Blockly to download the latest version of our files via the download zip button. It can be found in the drop down after clicking on the green Code button. Make sure you downloading from the Main Branch. <br /> <br /> SmorphiBlocky is a visual graphical programming editor for Smorphi robots. It  Provide static type language blocks and code generators for programming on Smorphi robots. By dropping code blocks in the programme, C++ code will be generated which you can open in your Arduino IDE and upload to the Smorphi Master board. <br><br/>Features of SmorphiBlockly consist: <li>Programming Smorphi using drag and drop code blocks. <li>Uploads the code using Arduino IDE to Smorphi Master board <li>Useful "code block warnings". <li>Compatible with any Smorphi robots, Arduino and ESP32 related boards. <li>Works on Windows / Linux. <br></br>
2 | [Setup SmorphiBlocky] <br><br /> Unzip the downloaded zip file. In the Smorphi-Blockly-main folder, click on <u>arduexec->server->start</u> <br><br>After clicking on <u>start</u>, the programme will open. This will be where you will work with SmorphiBlocky.<br /><br />
3 | [Blockly code blocks] <br><br /> Blockly code On the interface, you can see the first 4 tabs mentioning Smorphi. This 4 tabs contain code blocks that you can use regarding Smorphi. <br></br> The rest are common code blocks that you can use generally.<br /><br />
4 | [How to use SmorphiBlockly] <br><br /> If you take a closer look, you will see that these code blocks look like puzzles pieces. You can think of building your code like matching puzzles.<br /><br /> INSERT IMAGE <br /><br /> Some code blocks have missing piece in them, so you will have to fill in the missing code block.<br /><br />
5 | [Setup your Arduino IDE] <br><br />In order to run the code from SmorphiBlockly, we will need you to install the required Smorphi libraries into your Arduino IDE. You can refer to [Exercise 2](https://github.com/WefaaRobotics/Smorphi/wiki/Exercise-2) for more information. 
6 | [Test your setup] <br><br /> Place the following code blocks into the programme. Once you done click on the yellow button to open the code in Arduino IDE<br /><br />![](INSERTLINIK)<br /><br />Upload your code from the Arduino IDE to the Smorphi Masterboard. Once upload is completed, press on the ENABLE button on the masterboard. <br /><br />Your Smorphi should move forward for 3 seconds, stop for 3 seconds and then repeat. <br /><br /> NOTE: Usually, when you upload the code to the master board, the process should complete automatically. However, sometimes the upload will be stuck at ‘connecting……’ <br /><br />![](https://github.com/WefaaRobotics/Smorphi-Wiki/blob/main/Robot%20exercises%20images/2/2.13.png)<br /><br /> There are 2 solutions for this. <ol><li>Before it resolves into an error, press and hold the Boot button and click the enable button on the Master board at the same time, then release and wait. The code should complete the upload to the master board. </li><li>You can unplug and reconnect the USB cable from the Master board to your computer and then reupload the code.</li></ol> <br /><br />