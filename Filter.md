# CAN ELM 327 adaptation

## Introduction
This is an implentation of the CAN ELM 327 adaptation. It uses messages in OpenXC-Json-Format, and builds a current  value-database. The data is received from the [OpenXC Simulator] (https://github.com/openxc/openxc-vehicle-simulator) or directly via hardware from the [ELM327 Module](http://elmelectronics.com/DSheets/ELM327DS.pdf). This database is used by the [TTWorkbench] (https://github.com/TestingTechnologies/Play-ITS-2015/tree/master/TTCN) for further treatment. If the messages are received directly from the hardware, it is necessary to convert the messages to a human friendly format. The TTWorkbench initiate the process by sending a START-Message which contains the desired type of Data(e.g. vehicle speed) and the interval in which this data should be received. If at least one valid entry is in the datatable, one thread per entry is running, which send the data out of the datatable to the workbench in the requested interval. Also another thread is running, which refreshes the data inside of the datatable using received data from the Simulator respectively ELM327. If the TTWorkbench sends a STOP-Message which contains the type to stop, the corresponding entry in the datatable will be deleted.


## Instruction

```
Using the Simulator:
A.1.) Download the OpenXC Simulator
A.2.) Edit the pip-requirements.txt file to:
Flask==0.10.1
Jinja2==2.7
MarkupSafe==0.18
Werkzeug==0.9.2
distribute==0.7.3
itsdangerous==0.22
wsgiref==0.1.2
A.3.) Follow the instructions to start the simulation
A.4.) Start the TTWorkbench
A.5.) Start the campaign Car2X_Testcases_Simulator.clf
A.6.) If you want to run the OpenXcSimulator on a remote host, 
go to the parameter view and edit the host value to the 
corresponding destionation ip adress.

Using ELM327-Bluetooth:
B.1.) Connect the Hardware using Bluetooth
B.2.) Research the Bluetooth Device name (e.g. OBDII)
B.4.) Start the TTWorkbench
B.5.) Start the campaign Car2X_Testcases_Bluetooth.clf
B.6.) If the device name differs from "OBDII", go to the 
parameter view and edit device name to your device name.


Using the ELM327-Serialport:
C.1.) Connect the Hardware via RS232 serial port
C.2.) Detect the outgoing COM-Port (e.g. COM4)
C.3.) Determine your device baudrate
C.4.) Edit the module parameters to:
C.5.) Start the TTWorkbench
C.6.) Start the campaign Car2X_Testcases_RS232.clf
C.7.) If the your used COM-Port differs from "COM4" 
or your device baudrate differs from "9600", go 
to the parameter view and edit these entries.


In all cases:
X.1.) Unload the testcampaign
X.2.) Start the TTMan server
X.3.) Now you are able to connect the HMI-App with your ip address
X.4.) You are ready to run your tests.
```

## Data-Table
The data-table has following entries:

- steering_wheel_angle
- torque_at_transmission
- engine_speed
- vehicle_speed
- accelerator_pedal_position
- parking_brake_status
- brake_pedal_status
- transmission_gear_position
- gear_lever_position
- odometer
- ignition_status
- fuel_level
- fuel_consumed_since_restart
- door_status
- headlamp_status
- high_beam_status
- windshield_wiper_status
- latitude
- longitude

And looks like this:

| OpenXC-Key    | OBD2-Key                 | ValueA | EventValue | Timestamp  |
|---------------|--------------------------|--------|------------|------------|
| vehicle_speed | 0D                       |        |            | 1424944430 |
| engine_speed  | 0C                       | 3267   |            | 1424942430 |
| door_status   | (depends on manufacturer | driver |    true    | 1424945123 |

## Used Software
- [OpenXC Simulator] (https://github.com/openxc/openxc-vehicle-simulator)
- [OpenXC message Format] (https://github.com/openxc/openxc-message-format)
- [OpenXC] (https://github.com/openxc)

## Used Libraries
- java json
- [java simple serial port](https://code.google.com/p/java-simple-serial-connector/)
- [bluecove](http://bluecove.org/)

## Similar Repositories
- [java-cardiag](https://github.com/dmatej/java-cardiag)
- [obd-java-api](https://github.com/pires/obd-java-api)

## Used Hardware
- [ELM327 Module](http://elmelectronics.com/DSheets/ELM327DS.pdf)
- CAN compatible Car

