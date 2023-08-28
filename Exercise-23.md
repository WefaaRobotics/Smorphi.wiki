``## Items needed:
* An assembled Smorphi <sup>2</sup> robot
* A computer or laptop
* A USB to USB-C cable
* Stable Internet connection

## Objectives of exercise:
1. To upload the compiled source code onto smorphi via wireless modes using WiFi through OTA(Over the Air) method

<br />

Steps | Description
-- | --
1 | We recommend downloading visual studio code to edit the C++ and .h files : </ul>https://code.visualstudio.com/download .<br /><br /> ![](https://github.com/WefaaRobotics/Smorphi-Wiki/blob/main/Robot%20exercises%20images/23/1.jpg)<br /><br  />
2 | (For Windows)Go to This PC > Local Disk > Program Files(x86) > Arduino > libraries > OTA <br/><br/>(For MacOS) Go to Finder > Documents > Arduino > libraries > OTA<br/><br/> There, you would find the file called OTA.h<br /><br />
3 |  Right-click on the OTA.h file and then select “open with Visual Studio Code”<br><br/>![](https://github.com/WefaaRobotics/Smorphi-Wiki/blob/main/Robot%20exercises%20images/23/2.png)<br/><br/>
4 | Modify the OTA.h file by adding your own WiFi SSID and WiFi Password. Thereafter, Save it.<br /><br/>![](https://github.com/WefaaRobotics/Smorphi-Wiki/blob/main/Robot%20exercises%20images/23/3.png)<br/><br/>
5 | In your Arduino IDE, open a new file and add in the following lines of code <br /><br /> `#include<OTA.h>` <br /><br /> `OTA ota;` <br /><br /> `void setup(){` <br /><br />  `Serial.begin(115200);` <br /><br />  `ota.begin();` <br /><br /> `}` <br /><br /> `void loop(){`<br /><br />`}`<br /><br /> After including the above code snippets in a new Arduino file, it should look like this <br /><br />![](https://github.com/WefaaRobotics/Smorphi-Wiki/blob/main/Robot%20exercises%20images/23/4.png)<br/><br/>
6 | Upload the code to your Masterboard and when it is done, open your serial monitor and the IP address should be there. <br /><br />![](https://github.com/WefaaRobotics/Smorphi-Wiki/blob/main/Robot%20exercises%20images/23/5.png)<br/><br/>Copy the IP address from the serial monitor and paste the IP address on your web browser. Add in “/update” after the IP address.(NO spaces needed). <br /><br />![](https://github.com/WefaaRobotics/Smorphi-Wiki/blob/main/Robot%20exercises%20images/23/6.png)<br/><br/>
7 | Note that, In order for any code to be uploaded via the OTA method, the following 3 lines of code must be included in your source code. <br /><br /> `#include<OTA.h>` <br /><br /> `OTA ota;` <br /><br /> `ota.begin();` <br /><br /> 
8 | After the code is completed, save the file and select “Sketch → Export compiled Binary" on the menu bar of the Arduino IDE<br /><br />![](https://github.com/WefaaRobotics/Smorphi-Wiki/blob/main/Robot%20exercises%20images/23/7.png)<br /><br /> After it has completed exporting, there will be a new file in the user specified location <br /><br />
9 | Now you can upload the exported “.bin” file on the OTA website on your web browser and it will be uploaded over the WiFi network without any USB to USB-C cable connection. <br /><br />![](https://github.com/WefaaRobotics/Smorphi-Wiki/blob/main/Robot%20exercises%20images/23/8.png)<br/><br/>
