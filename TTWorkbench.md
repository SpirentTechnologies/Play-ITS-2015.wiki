# TTWorkbench Component

## Description
The TTWorkbench component is the main component, which contains the logical rules for the test cases. It communicates on one side with [Filterer](https://github.com/TestingTechnologies/Play-ITS-2015/wiki/Filterer), which return requested values. 
On the other side it communicates with the HMI, which delegates order of the main component to the user. Additionally the user can choose in the HMI which test case wil be executed. So the comunication between main component and HMI is bidirectional.

