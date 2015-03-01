# TTWorkbench Component

## Description
The TTWorkbench component is the main component, which contains the logical rules for the test cases. It communicates on one side with [Filterer](https://github.com/TestingTechnologies/Play-ITS-2015/wiki/Filterer), which return requested values. 
On the other side it communicates with the HMI, which delegates order of the main component to the user. Additionally the user can choose in the HMI which test case wil be executed. So the comunication between main component and HMI is bidirectional.

## Filterer request
The request contains an OpenXC-key, which will be send as charString. As response also a charString is received, which contains the corresponding value. 

## HMI communication
For each testcase a sperate port is definded. The HMI sends a request on one of the defind ports. After the execution and validation the result is returned. Furthermore there exist a port for user commands (i.e. "Speed up!"; "Break!").  
