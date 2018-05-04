Since we want to perform a fluid-structure interaction scenario, we couple the Fluid Solver to a Structure Solver. Again, we try to keep the solver as simple as possible. The main difference with respect to the preCICE API calls is that the Structure Solver uses a different model and writes and reads different data than the Fluid Solver. Generally, the preCICE API calls are very similar for both solvers. Therefore, refer to the explanation of the [Fluid Solver Serial API](https://github.com/precice/precice/wiki/Fluid-Solver-Serial-API) for an explanation of the whole code. In the following, we only explain the parts of code that differ from the Fluid Solver.

***
```cpp
if (argc != 3) 
{
    cout << endl;
    cout << "Usage: " << argv[0] << " configurationFileName N" << endl;
    cout << endl;
    cout << "N:     Number of mesh elements, needs to be equal for fluid and structure solver." << endl;
    return -1;
}
std::string configFileName(argv[1]);
int N = atoi(argv[2]);
```

After successful compilation, the `structure_solver` program requires as input 2 elements:

* **configFileName:** Name of the configuration file - this must be the same configuration file that was defined previously. You may, for example, use one of the configuration files provided at [elastictube1d/ConfigurationFiles](https://github.com/precice/elastictube1d/tree/master/ConfigurationFiles) for this purpose. **This configuration file has to be the same as the one used for the `FLUID` solver.**
* **N:** The number of mesh elements, which in our example must be equal for both solvers (this is specific to this example only!).

*example parameter set:* 

A set of values that is known to converge: N=100

***

```cpp
std::string solverName = "STRUCTURE";
SolverInterface interface(solverName, 0, 1);
interface.configure(configFileName);
```

This part of code is identical to the code for the Fluid Solver. The only exception is that we are creating a `SolverInterface` using the `solverName = "STRUCTURE"`.

***

```
double *crossSectionLength, *pressure;
int dimensions = interface.getDimensions();
crossSectionLength = new double[N + 1]; // Second dimension (only one cell deep) stored right after the first dimension: see SolverInterfaceImpl::setMeshVertices
pressure = new double[N + 1];
double* grid;
grid = new double[dimensions * (N + 1)];

for (int i = 0; i <= N; i++) {
  crossSectionLength[i] = 1.0;
  pressure[i] = 0.0;
  for (int dim = 0; dim < dimensions; dim++)
    grid[i * dimensions + dim] = i * (1 - dim); // Define the y-component of each grid point as zero
}
```

This section of the solver's code declares and initializes all variables used in the solid solver and their temporary buffers, namely `pressure` and `crossSectionLength`. Here, we also create the `grid`, which has to be 2-dimensional - we defined it this way in the configuration file (as preCICE does not yet fully support 1D solvers). 

This section is, again, very similar to the Fluid Solver. However, we can ignore the fluids velocity, since it is irrelevant for the `STRUCTURE` solver.

***

```cpp
if (interface.isActionRequired(actionWriteInitialData())) {
    interface.writeBlockScalarData(crossSectionLengthID, N + 1, vertexIDs, crossSectionLength);
    interface.fulfilledAction(actionWriteInitialData());
}
```

Comparing these lines of code to the Fluid Solver, we see that the `STRUCTURE` solver writes the initial displacements, i.e. `crossSectionLength`.

***

```cpp
if (interface.isReadDataAvailable()) {
    interface.readBlockScalarData(pressureID, N + 1, vertexIDs, pressure);
}
```

In our example, for the `STRUCTURE` solver, `pressure` is read.

***

```cpp
if (interface.isReadDataAvailable()) {
    interface.readBlockScalarData(pressureID, N + 1, vertexIDs, pressure);
}
```
This action code checks if there is initial data available to be read. If yes, it reads that data into the dataset with the appropriate ID. In our example, for the `STRUCTURE` solver, pressures are read.

***

```cpp
while (interface.isCouplingOngoing()){
}
```

The main execution occurs in this block. Here the structure problem is solved.

***

```cpp
for (int i = 0; i <= N; i++) {
    crossSectionLength[i] = 4.0 / ((2.0 - pressure[i]) * (2.0 - pressure[i]));
}
```

This is the actual solver step where the equations for the structure region are solved. The new displacement `crossSectionLength` is computed from the stresses `pressure`.

***

```cpp
interface.writeBlockScalarData(crossSectionLengthID, N + 1, vertexIDs, crossSectionLength);
precice_dt = interface.advance(dt);
interface.readBlockScalarData(pressureID, N + 1, vertexIDs, pressure);
```

The first line writes the displacements, i.e. ```crossSectionLength```, to the preCICE data structures. Then, interface.advance(dt); triggers the actual coupling causes. Finally, the solver reads the stresses, i.e. ```pressure```.

