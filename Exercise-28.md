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
2 | [How to set up the HuskyLens]  To quickly understand the functionalities and the usage of the HuskyLens with Smorphi, let’s download the HuskyLens library which allows you to communicate between HuskyLens and Smorphi. Link to download library:(https://codeload.github.com/HuskyLens/HUSKYLENSArduino/zip/master)<br /><br />
3 | [Link the Pixycam to your computer]<br /><br />Once the installation procedure of the software is complete, we can now connect the Pixycam to our PC. On the back side of the Pixycam a Mini-USB type connector can be found. Get the suitable cable from the Pixycam box, and then connect the Pixycam to your computer. <br /><br /> Once your Pixycam is connected successfully, you should be able to see the video stream from your Pixycam on the PixyMon.<br /><br />
4 | [Exercise, inbuilt colour detection]<br /><br />Let’s make Pixy learn the object to detect. The device will recognize the item depending on its colour, thus it is important that the object you choose is of a single colour. Choose any object you like. Place the object to detect before the camera lens, then from the Action menu, select “Set Signature 1…”.<br /><br />![](https://github.com/WefaaRobotics/Smorphi-Wiki/blob/main/Robot%20exercises%20images/15/2.png)<br /><br /> Once this has been done, highlight the body of the object on the PixyMon videofeed, by keeping the left mouse button pressed and drag it across the area of colour you want. By releasing the mouse button, the video camera will memorize the item’s colour.<br /><br />Now, if you move the Pixycam around in your environment, you should be able to see that, on your PixyMon screen, there will be boxes that are labelled S=1 recognising similar colours to what you have indicated. For example, if you have used a red item to set the colour, the Pixycam will now recognise red coloured objects and surround them with a box labelled S=1.<br /><br />
5 | [Further exploration]<br /><br />There is a lot more things you can do with the Pixycam and one of it is improving its object detection accuracy. You can find out more about this here: https://docs.pixycam.com/wiki/doku.php?id=wiki:v2:some_tips_on_generating_color_signatures_2 <br /><br />There are also some other functions the Pixycam can do which you can see under the Program tab. <br /><br />![](https://github.com/WefaaRobotics/Smorphi-Wiki/blob/main/Robot%20exercises%20images/15/3.png)<br /><br />You can perform a quick google search to find out what the other functions does and try them out!
