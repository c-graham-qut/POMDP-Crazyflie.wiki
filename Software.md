## Requirements
1. Software Toolkit
2. Bitcraze Crazyflie Libraries and Dependencies
3. Linux Distribution - Ubuntu v20.04

## Crazyflie Client

### Modify Drone Radio Number

## How do I make my own function? 

Example:
In order for a custom function to be recognized by the main POMDP solver the function contents are defined in 'DronesModel.cpp' then called in 'DronesModel.hpp' as an 'override' function. Then, a 'dummy' function is created in 'Model.cpp' (without any contents) and then called in 'Model.hpp'. This allows the POMDP solver to recognize your new function and can call it within the main POMDP simulation files. 

## Important Files

### flight.cpp
This file holds the 'main()' method for running this simulation.

### Simulator.cpp

Writes the state in 'output.txt'. Lines 342 - 349.

This file holds the main 'While' loop for the simulation. 
```
double Simulator::runSimulation(){}
```

### Model.cpp



## Variables and Classes
This section will highlight important classes or variables within the software toolkit that can assist with modification and/or understanding of how the code works.

### _def_ drone_control(n, a, stop_event):
This function handles all the communication and control with the drones. 

This function is located within the main python script 'mdf.py'.

The file is located in the following directory: 
```
.../src/problems/drones/
```

### _def_ share_current_states(scf, Label):
This function shares the drones current positions with the global variables in the main python script 'mdf.py'


### 'SwarmVec'
The definition of this vairable is located within 'GridPosition.hpp' as the following:
```
typedef std::vector<GridPosition> SwarmVec;
```

This variable is located within the 'GridPosition.hpp' file in the following directory:
```
.../src/problems/shared
```

## Measurement Models

[Lighthouse Positioning System Model](https://www.bitcraze.io/documentation/repository/crazyflie-firmware/master/functional-areas/lighthouse/kalman_measurement_model/)