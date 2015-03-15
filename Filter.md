# CAN ELM 327 adaptation

## Introduction
This is an implentation of the CAN ELM 327 adaptation. It uses messages in OpenXC-Json-Format, and builds a current  value-database. The data is received from the [OpenXC Simulator] (https://github.com/openxc/openxc-vehicle-simulator) or directly via hardware from the [ELM327 Module](http://elmelectronics.com/DSheets/ELM327DS.pdf). This database is used by the [TTWorkbench] (https://github.com/TestingTechnologies/Play-ITS-2015/tree/master/TTCN) for further treatment. If the messages are received directly from the hardware, it is necessary to convert the messages to the OpenXC message format. The TTWorkbench initiate the process by sending a START-Message which contains the desired type of Data(e.g. vehicle speed) and the interval in which this data should be received. If at least one entry in the datatable has a valid interval-value, a thread is running, which sends the data out of the datatable to the workbench in the requested intervall. Also another thread is running, which refreshes the data inside of the datatable using received data from the Simulator respectively ELM327.

## Data-Table
The data-table has follwing entries:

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

| OpenXC-Key    | OBD2-Key                 | ValueA | ValueB | Timestamp  | Interval|
|---------------|--------------------------|--------|--------|------------|---------|
| vehicle_speed | 0D                       |        |        | 1424944430 |   500   |
| engine_speed  | 0C                       | 3267   |        | 1424942430 |  1500   |
| door_status   | (depends on manufacturer | driver | true   | 1424945123 |  3000   |

## Used Software
- [OpenXC Simulator] (https://github.com/openxc/openxc-vehicle-simulator)
- [OpenXC message Format] (https://github.com/openxc/openxc-message-format)
- [OpenXC] (https://github.com/openxc)

## Used Hardware
- [ELM327 Module](http://elmelectronics.com/DSheets/ELM327DS.pdf)
- CAN compatible Car

## Instruction

```
1.a.) Start the OpenXC Simulator
1.b.) Connect the Hardware
2.) run file.jar
```
