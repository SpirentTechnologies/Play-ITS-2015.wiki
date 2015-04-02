# Installation Guide

***

## CANFilter

***

## TestCoreLogic on TTworkbench

Simply clone the git project and import it into TTworkbench. Your can start the TTman server and test cases as usual.

## HMI

Carry out the following steps to prepare the HMI:

1. Enable installation of third party applications on your Android device
2. Copy the APK file to a folder of your choice on your Android device and install it
3. Adjust the ```sources.xml``` as required. Ensure that any defined test cases also exist in the TestCoreLogic
4. Adjust the ```config.properties``` as required
5. Copy both files to the directory ```Android/data/com.testingtech.car2x.hmi/files```
6. Ensure the TTman server is running and provide the server's IP when you start the application

***

## Troubleshooting

* Please consider to unload any campaign loader file (*.clf) from the TTCN-3 Execution Management Perspective before your run the TTman Server via TTworkbench. Otherwise you may get an error concerning the licence of your TTworbench.

* Please consider to restart the HMI App and the TTman server for each test case you want to run.

***