# Setup of the Fluid Simulation with SU2

Before starting the coupled simulation, a single physics -- not coupled -- fluid simulation with SU2 is run. 
This way, we obtain an approximation for velocity and pressure fields and can use it as an initial condition for the coupled simulation. The output of the single physics simulation is stored in 'initial_flow_000000.dat'. It is provided together with other files in the [tutorial repository](https://github.com/precice/tutorials).

To run the simulation with SU2, a configuration `euler_config_coupled.cfg` and a mesh file `fluidMesh.su2` are needed. 
The following mesh is used:

[[images/su2mesh.png]]

In this tutorial, we limit our discussion to the parts of the configuration file that are related to preCICE.
A detailed description of simulating with SU2 with multiple examples can be found in the [SU2 repository](https://github.com/su2code/SU2/tree/master/TestCases).

The first part of the configuration file sets the options for coupling SU2 with preCICE. 
These settings specify the location of the preCICE configuration file, as well as the interface where the data between fluid and solid solvers is exchanged. 

```js
% ------------- PRECICE PROBLEM DEFINITION ------------%

PRECICE_USAGE= YES
%
PRECICE_CONFIG_FILENAME= ./precice-config.xml
%
PRECICE_WETSURFACE_MARKER_NAME= wetSurface
%
PRECICE_NUMBER_OF_WETSURFACES= 1
```

The remaining part of the configuration file describes the solver settings for our example. 
In particular, we specify that we want to solve the Euler equations, set appropriate boundary conditions and specify parameters for numerical methods.
We also define the input mesh file `fluidMesh.su2`, the initial flow field 'initial_flow_000000.dat', and set output options.

After all these options are set appropriately, SU2 can be used for the fluid part of the coupled simulation. 