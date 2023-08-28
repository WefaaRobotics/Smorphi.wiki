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
