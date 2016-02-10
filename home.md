#USER GUIDE FOR FORAGING TECH
##- About Foraging Tech -
Foraging Tech is an application to operate Parrot AR. Drone 2.0 quadrocopter under Android platform. It is a part of research project ‘Drones for foraging’, under the supervision of Dr. Carl DiSalvo. The purpose of this application is for implementing detecting fruits, evading obstacles while flying, autonomous flying to gather data related to foraging. The application is still under development, but it can bring huge impact on the industry when all features are fully implemented.

##- Features Notes -
###1. Manual Control
There are two kinds of mode in Foraging Tech. First mode is manual control mode. In manual control mode, there is two joysticks on the left and right bottom of screen. Left joystick is for moving forward / backward / left / right. It moves based on the current orientation of drone, not the orientation of user, or device. Right joystick is for turning left / right, or moving up / down. Emergency button should be treated carefully because it cuts off power of motors instantly. If it falls from high position, it will break legs. Also, Emergency button can be used for recalibrating drone’s orientation after drone hits something and falls down. When user presses Emergency button, it changes into Calibrating button. Hit again to take off drone again after collision.

###2. Image Processing
In manual control mode, there is a list of 4 kinds of image processing on the upper center of the screen: 1) Canny Edge Detection, 2) Hough Circles, 3) Hough Circles with only Red color, 4) Hough Circles with only Red color (Threshold mode). On the right side, the processed image is shown simultaneously with original image. By clicking the upper left button, user can save the original image in a sdcard of Android device. By clicking the button under the processed image window, user can save the processed image in a sdcard. If sdcard is not inserted on a device, image will not be saved. The directory of images is ‘/storage/emulated/0/DCM/ForagingTech/’

###4. Navigating Mode 
Navigating mode is originally designed to send a drone to specific position on the map and collecting data on that position. For now, drone navigates following the path user configures and save a picture whenever user clicks the button under the video streaming window.

###5. Procedure of Navigating
1) Press Reset Path button to reset path as basic triangular path from current device position. Click the path line and move circles around each vertex to change the path. There is a small UI error, so if the path is not changed properly, click other area of map and re-select path again.
2) Press Configure Path button to save current path. The change after configuring path will not be affected when drone navigating. User needs to re-configure path after changing.
3) Press Take Off button. If a drone doesn’t take off, press Emergency button twice to re-calibrate orientation.
4) Start Navigating button to start navigating, or Press Stop Navigating button to stop navigating.
Demo video for the navigating mode can be found in this link: http://youtu.be/NWHXcDzO0xw

##- Important Notes -
There are many user-convenient features are not implemented, because it is still under development.

###1. Image File Browser 
Foraging Tech use OpenCV for Android to do image processing. If user first installs Foraging Tech, the pop-up windows shows up to ask install OpenCV Manager. If user clicks Yes, It will redirect the Google Market to download OpenCV Manager.

###2. Image File Browser
There is no built-in image browsing system in Foraging Tech. For this reason, user needs to use other application to see the images that he/she saves through Foraging Tech application. The base directory of SD Card is /storage/emulated/0/DCM/ ForagingTech/. 
The left image is My Files application which most of Android devices has it.

###3. Map Files
Foraging Tech cannot use Google Map API because a device has to connect with a drone instead of connecting to Internet. Because of this reason, Map files should be downloaded from MapsForge site and saved in specific folder of a SD Card. 

3-1. Downloading Map
To see a map in Navigating Mode, user needs to download map files from http://download.mapsforge.org/
Map files are split into each area. For instance, user needs to download georgia.map to see the buildings and loads of Georgia area.

3-2. Save In SD Card 
After downloading maps that user needs to, user needs to put map files into SD Card of Android device. The directory of map files is ‘/storage/emulated/0/

3-3. Select Map
After putting map files into SD Card, user can see the list of map files in Navigating Mode. User doesn’t need to select a map every time, because application remember the file name of last selected map.
 
##- Dev Notes -
1. ARDroneForP5: Foraging Tech used ARDroneForP5 to get the socket communication between Android device and a parrot. ARDroneForP5 source code can be found in https://github.com/shigeodayo/ARDroneForP5
2. AR. Drone 2.0: Parrot released the SDK 2.0 package for developing various platforms. It’s not easy to modify in Android platform because it uses c language internally. However, the pdf documentation is useful to find the socket communication for operating drone. AR. Drone 2.0 SDK can be download from here: https://projects.ardrone.org/attachments/download/514/ARDrone_SDK_2_0_1.tar.gz
3. OpenCV for Android: OpenCV provides many useful libraries for processing image. Foraging Tech uses OpenCV for Android to apply Canny Edge Detection, and Hough Circles. OpenCV for Android can be downloaded from here: http://opencv.org/
4. HelloMap3D: HelloMap3D is library for Android to show maps on Android fragment. This library is useful because it can import map files stored in SD Card. HelloMap3D project can be found here: https://github.com/nutiteq/hellomap3d
5. MapsForge: MapsForge is a project of creating open source map files. MapsForge map files can be imported through HelloMap3D library. MapsForge project can be found here: https://code.google.com/p/mapsforge/

##- Release Notes -
1. Foraging Tech application is still under development, so user cannot download from Google Market. There is a ways to install Foraging Tech on Android device, through Foraging Tech git hub: https://github.com/happykarl/ForagingTech. There is ForagingTech.apk file under /bin/ directory. Put ForagingTech.apk file in Android device and install through file browser.
2. If you have any question or critical bug related Foraging Tech, contact developer, Karl Kim: captainwhale52@gmail.com
