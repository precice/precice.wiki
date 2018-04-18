preCICE offers methods for communication, interpolation and numerical coupling between two separate solver implementations - each with its separate mesh, operations etc. As a user, our first job was to define the configuration file `precice_config.xml`. We now take a look at the implementations of the two participating solvers, starting with [`fluid_solver.cpp`](https://github.com/precice/elastictube1d/blob/master/FluidSolver_Serial/fluid_solver.cpp). 

Note, that the purpose of the solvers shown here is to illustrate the positioning and functions of preCICE commands that are responsible for effective coupling; as a result, the solvers themselves are quite simple. Of course, actual programs could be much more complex. 
Okay, let's begin!

***

```cpp
if (argc != 5)
{
    cout << endl;
    cout << "Usage: " << argv[0] <<  " configurationFileName N tau kappa" << endl;
    cout << "N:     Number of mesh elements, needs to be equal for fluid and structure solver." << endl;
    cout << "tau:   Dimensionless time step size." << endl;
    cout << "kappa: Dimensionless structural stiffness." << endl;
    return -1;
}

std::string configFileName(argv[1]);
int N        = atoi(argv[2]);
double tau   = atof(argv[3]);
double kappa = atof(argv[4]);
```

After successful compilation, the `fluid_solver` program requires as input 4 inputs:

* **configFileName:** Name of the configuration file - this must be the same configuration file that was defined previously. You may, for example, use one of the configuration files provided at [elastictube1d/ConfigurationFiles](https://github.com/precice/elastictube1d/tree/master/ConfigurationFiles) for this purpose.
* **N:** The number of mesh elements, which in our example must be equal for both solvers (this is specific to this example only!).
* **tau:** The dimensionless time step-size (see the [problem definition document] (Case-Description)).
* **kappa:** The dimensionless structural stiffness.

This snippet ensures, that the program terminates if the right number of arguments are not provided, else they are read into the respective variables.

*example parameter set:* 

A set of values that is known to converge: N=100, tau=0.01, kappa=100

***

```cpp
std::string solverName = "FLUID";
SolverInterface interface(solverName, 0, 1);
interface.configure(configFileName);
```

It is important to use the same name for the participant solver as the one used in the configuration file. Using this `solverName`, preCICE creates a `SolverInterface` instance called `interface`. All preCICE-related tasks are done through this interface. Since the fluid solver runs in serial with assign rank 0 and communicator size 1. 
With this `interface` object, we configure the participant based on the parameters specified in `configFileName`.


***

```cpp
int dimensions = interface.getDimensions();
double *velocity, *velocity_n, *pressure, *pressure_n, *crossSectionLength, *crossSectionLength_n, *grid;

velocity     = new double[N+1];  // Velocity
velocity_n   = new double[N+1];
pressure     = new double[N+1];  // Pressure
pressure_n   = new double[N+1];
crossSectionLength     = new double[N+1];  // Cross Section Length
crossSectionLength_n   = new double[N+1];
grid  = new double[dimensions*(N+1)];

for (int i = 0; i <= N; i++)
{
    velocity[i]   = 1.0 / ( kappa * 1.0 );
    velocity_n[i] = 1.0 / ( kappa * 1.0 );
    crossSectionLength[i]   = 1.0;
    crossSectionLength_n[i] = 1.0;
    pressure[i]   = 0.0;
    pressure_n[i] = 0.0;
    
    for (int dim = 0; dim < dimensions; dim++)
        grid[i*dimensions + dim]= i*(1-dim);
}
```

This section of the solver's code declares and initializes all variables used in the fluid solver and their temporary buffers, namely `velocity`, `pressure` and `crossSectionLength`. Here, we also create the `grid`, which has to be 2-dimensional - we defined it this way in the configuration file (as preCICE does not yet fully support 1D solvers). 

***

```cpp
int meshID = interface.getMeshID("Fluid_Nodes");
int aID = interface.getDataID("CrossSectionLength", meshID);
int pID = interface.getDataID("Pressure", meshID);
```

These lines basically ask the `interface` object to provide IDs to the mesh and the data on it.

***

```cpp
int *vertexIDs;
vertexIDs = new int[(N+1)];
interface.setMeshVertices(meshID, N+1, grid, vertexIDs);
```

These lines declare the actual coupling interface of the fluid solver. The function `setMeshVertices(..)` ensures that preCICE associates `vertexIDs` with `grid`. Here, the inputs are: `meshID` (the ID of the fluid mesh), `N+1` (the number of vertices), and `grid` (the grid used by the fluid solver). The output is stored in vertexIDs, an array of IDs, one per vertex.  

***

```cpp
interface.initialize();
int t = 0;
```

An important prerequisite of this step is that `configure()` has been successfully executed. Two important things happen in this one step:
* Communication between the coupling partners is established.
* The mesh `Structure_Nodes` is received from the partner (as specified in the configuration).

***

```cpp
if (interface.isActionRequired(actionWriteInitialData())) {
    interface.writeBlockScalarData(pressureID,N+1,vertexIDs,pressure);
    interface.fulfilledAction(actionWriteInitialData());
}
```

preCICE uses actions to check if a particular task needs to be done at that moment. It consists of the following steps: 
* Provide a string that describes the action to be checked - in this case it is `actionWriteInitialData()` i.e., the action of writing initial data
* This string is sent as argument to the funtion `isActionRequired(..)`. This function returns `true` if the action needs to be performed.
* If `true`, we perform the necessary task(s) - here, the stresses, i.e. `pressure`, data is written to `vertexIDs`.
* preCICE is then informed, that the action has been performed, using `fulfilledAction(..)`.

The function writeBlockScalarData(..) takes as input `pressureID` (ID of the data to be written), `N+1` (the number of vertices), `vertexIDs` (the vertex IDs), and `pressure` (the data source).

***

```cpp
interface.initializeData();
```

In the previous step, the solvers had (if enabled) written the initial data. Therefore, after successfully finishing that step, the solvers exchange this data and initialize their data values. Note that, `initialize()` must have been called successfully for this statement to be executed.
Note, that although this function is optional, there is no harm in calling it even if it is not required - preCICE recognizes that there is no initialization required (from the XML configuration file).

***

```cpp
if (interface.isReadDataAvailable()) {
    interface.readBlockScalarData(crossSectionLengthID,N+1,vertexIDs,crossSectionLength);
}
```

This action code checks if there is initial data available to be read. If yes, it reads that data into the dataset with the appropriate ID. In our example, for the `FLUID` solver, displacements, i.e. `crossSectionLength`, are read.

***

```cpp
while (interface.isCouplingOngoing()){
}
```

The main execution occurs in this block. This statement allows the simulation to be stoped through preCICE (apart from, of course, through the participating solvers themselves).

***

```cpp
if (interface.isActionRequired(actionWriteIterationCheckpoint())){
      interface.fulfilledAction(actionWriteIterationCheckpoint());
}
```

For implicit coupling, it can be necessary to reload data in case of non-convergence in one iteration. Therefore, here, the user can store the current data, referred to as the iteration checkpoint. For our 1D example, however, this is not necessary. Still, the user needs to tell preCICE that the action is fulfilled.

***

```cpp
fluid_nl( crossSectionLength, crossSectionLength_n, velocity, velocity_n, pressure, pressure_n, pressure, t+1, N, kappa, tau, 0.0);
```

This is the actual solver step where the equations for the fluid region are solved.

***

```cpp
interface.writeBlockScalarData(pressureID, N+1, vertexIDs, pressure);
int dt = 0.01
interface.advance(dt);
interface.readBlockScalarData(crossSectionLengthID, N+1, vertexIDs, crossSectionLength);
```

The first line writes the stresses, i.e. ```pressure```, to the preCICE data structures.
Then, `interface.advance(dt);` triggers the actual coupling causes. Here, this means
* Mapping of written data (write mapping)
* (The second participant, the structure solver computes the post-processing - the quasi-Newton update.)
* Exchange of data between both solvers 
* Mapping of exchanged data (read mapping)

dt is the timestep by which the solvers advance in time. Finally, the solver reads the displacements, i.e. `crossSectionLength`.

***

```cpp
if (interface.isActionRequired(actionReadIterationCheckpoint())) // i.e. not yet converged
{
    interface.fulfilledAction(actionReadIterationCheckpoint());
}
else 
{
    t++;
    for (int i = 0; i <= N; i++)
    {
        velocity_n[i] = velocity[i];
	pressure_n[i] = pressure[i];
	crossSectionLength_n[i] = crossSectionLength[i];
    }
}
```
Here, the solver checks whether a reading of an iteration checkpoint is necessary or not. Such a re-start from a checkpoint is only necessary if the coupling sub-iteration has not converged. 
If convergence has occurred, the time-counter is incremented, and the old datasets are replaced with the new results. 

***

```cpp
interface.finalize();
```

Finally, after end of the simulation, `interface.finalize()` is called, which ensures that
* Communication channels are closed.
* Meshes and data structures are deallocated

***