## Items needed:
* An assembled Smorphi <sup>2</sup> robot
* HuskyLens set (can all be found in the HuskyLens box)
* A computer
* Internet connection
## Objectives of exercise:
1. Learn what is a HuskyLens
2. Learn how to set up a HuskyLens
3. Learn about the possible application of a HuskyLens
4. Broder perspective of HuskyLens application (link to CV, ML, AI)

<br />

Steps | Description
-- | --
1 | [Introducing the HuskyLens camera]<br /><br />HuskyLens offers seamless integration with Smorphi2 through UART or I2C protocols, empowering users with a versatile AI machine vision sensor featuring 7 distinct functionalities: face recognition, object tracking, object recognition, line tracking, color recognition, tag recognition, and object classification. With its intuitive interface, HuskyLens simplifies the process of implementing complex algorithms, making it ideal for enthusiasts seeking to embark on innovative and creative projects. More details on HuskyLens https://wiki.dfrobot.com/HUSKYLENS_V1.0_SKU_SEN0305_SEN0336 <br /><br />
2 | [How to set up the HuskyLens]<br /><br /> To quickly understand the functionalities and the usage of the HuskyLens with Smorphi, let’s download the HuskyLens library which allows you to communicate between HuskyLens and Smorphi. Link to download library:(https://codeload.github.com/HuskyLens/HUSKYLENSArduino/zip/master)<br /><br />
3 | [Connect the HuskyLens to Smorphi]<br /><br /> Follow the section/page number 49 and page number 50 of the Smorphi user manual for connecting your HuskyLens with the Smorphi.<br /><br />
4 | [Exercise, inbuilt face recognition]<br /><br />Let’s make HuskyLens for face recognition. This feature of HuskyLens can detect any face contour, recognize and track the learned face.<br /><br /> Direct the HuskyLens towards any face. Upon detection, the face will be enclosed by a white frame on the screen, accompanied by the label 'Face.' Position the '+' symbol over the detected face and short press the 'learning button' to learn it. Once trained, if the HuskyLens subsequently detects the same face, it will be enclosed by a blue frame bearing the label 'Face: ID1,' signifying successful recognition.<br /><br /> For more details please refer Section 7.1 Face Recognition in https://wiki.dfrobot.com/HUSKYLENS_V1.0_SKU_SEN0305_SEN0336#target_15 <br /><br /> Now if the learned face is detected by HuskyLens, it will recognise the ID of it. The ID of the recognized face along with other details such as the location and the size of the bounding box can be communicated with Smorphi through serial communication.<br /><br />
5 | Below is an example code for operating the robot using the face recognition feature of HuskyLens. You can upload the following code to Smorphi to test it out. Start with Smorphi configured to any shape other than an 'O' shape. When the recognized individual faces towards HuskyLens, Smorphi reconfigures into an 'O' shape from its current shape. For other individuals, Smorphi's shape remains unchanged.<br /><br />Code: <br /><br />`#include "HUSKYLENS.h"      // Library for HuskyLens`
`#include "SoftwareSerial.h" // Library for Software Serial`
`#include <smorphi.h>        // Library for Smorphi`

6 | [Further exploration]<br /><br />There is a lot more things you can do with the Pixycam and one of it is improving its object detection accuracy. You can find out more about this here: https://docs.pixycam.com/wiki/doku.php?id=wiki:v2:some_tips_on_generating_color_signatures_2 <br /><br />There are also some other functions the Pixycam can do which you can see under the Program tab. <br /><br />![](https://github.com/WefaaRobotics/Smorphi-Wiki/blob/main/Robot%20exercises%20images/15/3.png)<br /><br />You can perform a quick google search to find out what the other functions does and try them out!
