# Installation Guide

***

## CANFilter

Using the Simulator:

1. Download the OpenXC Simulator from http://openxcplatform.com/projects/simulator.html
2. Edit the pip-requirements.txt file to: | Flask==0.10.1 | Jinja2==2.7 | MarkupSafe==0.18 | Werkzeug==0.9.2 | distribute==0.7.3 | itsdangerous==0.22 | wsgiref==0.1.2 |
3. Follow the instructions to start the simulation
4. Start the TTWorkbench
5. Start the campaign Car2X_Testcases_Simulator.clf
6. If you want to run the OpenXcSimulator on a remote host, go to the parameter view and edit the host value to the corresponding destionation ip adress.

Using ELM327-Bluetooth:

1. Connect the Hardware using Bluetooth
2. Research the Bluetooth Device name (e.g. OBDII)
3. Start the TTWorkbench
4. Start the campaign Car2X_Testcases_Bluetooth.clf
5. If the device name differs from "OBDII", go to the parameter view and edit device name to your device name.


Using the ELM327-Serialport:

1. Connect the Hardware via RS232 serial port
2. Detect the outgoing COM-Port (e.g. COM4)
3. Determine your device baudrate
4. Edit the module parameters to:
5. Start the TTWorkbench
6. Start the campaign Car2X_Testcases_RS232.clf
7. If the your used COM-Port differs from "COM4" or your device baudrate differs from "9600", go to the parameter view and edit these entries.


In all cases:

1. Unload the testcampaign
2. Start the TTMan server
3. Now you are able to connect the HMI-App with your ip address
4. You are ready to run your tests.

***

## TestCoreLogic on TTworkbench

Simply clone the git project and import it into TTworkbench. Your can start the TTman server and test cases as usual. Either run the given campaign loader file (*.clf) or build a new one within TTworkbench.

## HMI

Carry out the following steps to prepare the HMI:

1. Enable installation of third party applications on your Android device
2. Copy the APK file to a folder of your choice on your Android device and install it
3. Adjust the ```Car2XHMI_App/sources.xml``` as required. Ensure that any defined test cases also exist in the TestCoreLogic
4. Adjust the ```Car2XHMI_App/config.properties``` as required
5. Copy both files to the directory ```Android/data/com.testingtech.car2x.hmi/files```
6. Ensure the TTman server is running and provide the server's IP when you start the application

***

## Troubleshooting

* Please consider to unload any campaign loader file (*.clf) from the TTCN-3 Execution Management Perspective before your run the TTman Server via TTworkbench. Otherwise you may get an error concerning the licence of your TTworbench.

* Please consider to restart the HMI App and the TTman server for each test case you want to run.

***