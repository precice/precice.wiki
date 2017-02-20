PreCICE offers ease in communication, interpolation and numerical coupling between two separate solver implementations - each with its separate mesh, operations etc. As a user, our first job was to define the configuration file `precice_config_for_1D_solvers.xml`. We now take a look at the implementations of the two participating solvers, starting with [`fluid_solver.cpp`](https://github.com/precice/elastictube1d/blob/master/FluidSolver_Serial/fluid_solver.cpp). 

Note, that the purpose of the solvers shown here is to illustrate the positioning and functions of PreCICE commands that are responsible for effective coupling; as a result, the solvers themselves are quite simple. Of course, actual programs could be much more complex. 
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

* Name of the configuration file - this must be the same configuration file that was defined previously.
* The number of mesh elements, which in our example must be equal for both solvers (this is specific to this example only!).
* The dimensionless step-size (see the [problem definition document] (Case_Description)).
* The dimensionless structural stiffness.

This snippet ensures, that the program terminates if the right number of arguments are not provided, else they are read into the respective variables.

***

```cpp
std::string solverName = "FLUID";
SolverInterface interface(solverName, 0, 1);
interface.configure(configFileName);
```

It is important to use the same name for the participant solver as the one used in the configuration file. Using this `solverName`, PreCICE creates a `SolverInterface` instance called `interface`. All PreCICE-related tasks are done through this interface. Since here we use only one process, we assign process ID 0 and only 1 solver process as arguments. With this `interface` object, we configure the participant based on the parameters specified in `configFileName`.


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

This section of the API declares and initializes all variables used in the fluid solver and their temporary buffers, namely `velocity`, `pressure` and `crossSectionLength`. Here, we also create the `grid`, which has to be at least 2-dimensional by definition for PreCICE. Thus, for the 1D case, the grid is forced to be 1D with the expression `i*(1-dim)` in the dimension loop.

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

These lines declare the actual wet surface of the fluid solver. The function `setMeshVertices(..)` ensures that PreCICE associates `vertexIDs` with `grid`. Here, the inputs are: `meshID` (the ID of the fluid mesh), `N+1` (the number of elements), and `grid` (the grid used by the fluid solver). The output is stored in vertexIDs, which basically represents the wet-surface between the solid and fluid domains. In this API, `vertexIDs` belongs to `FLUID`.

***

```cpp
interface.initialize();
int t = 0;
```

An important prerequisite of this step is that `configure()` has been successfully executed. Two important things happen in this one step:
* Communication to the coupling partner is established.
* The mesh `Structure_Nodes` is received from the partner.

***

```cpp
if (interface.isActionRequired(actionWriteInitialData())) {
    interface.writeBlockScalarData(pressureID,N+1,vertexIDs,pressure);
    interface.fulfilledAction(actionWriteInitialData());
}
```

PreCICE uses actions to check if a particular task needs to be done at that moment. It consists of the following steps: 
* Provide a string that describes the action to be checked - in this case it is `actionWriteInitialData()` i.e., the action of writing initial data
* This string is sent as argument to the funtion `isActionRequired(..)`. This function returns `true` if the action needs to be performed.
* If `true`, we perform the necessary task(s) - here, the `stresses` data is written to `vertexIDs`.
* PreCICE is then informed, that the action has been performed, using `fulfilledAction(..)`.

This piece of code checks if the initial data needs to be written. If yes, it writes that data from the details given as input. The function writeBlockScalarData(..) takes as input `pressureID` (ID of the data to be written), `N+1` (the number of elements), `vertexIDs` (wet-surface of `FLUID`, the data is written to this), and `pressure` (the data source).

***

```cpp
interface.initializeData();
```

In the previous step, the solvers had (if enabled) written the initial data. Therefore, after successfully finishing that step, the solvers exchange this data and initialize their data values. Note that, `initialize()` must have been called successfully for this statement to be executed.
Note, that although this function is optional, there is no harm in calling it even if it is not required - PreCICE recognizes that there is no initialization required (from the XML configuration file).

***

```cpp
if (interface.isReadDataAvailable()) {
    interface.readBlockScalarData(crossSectionLengthID,N+1,vertexIDs,crossSectionLength);
}
```

This action code checks if there is initial data available to be read. If yes, it reads that data into the dataset with the appropriate ID. In our example, for the `FLUID` solver, `displacements` are read.

***

```cpp
while (interface.isCouplingOngoing()){
}
```

The main execution occurs in this block, and it is executed until the simulation still needs to run (end of timestep etc.). This statement allows the simulation to be steered through PreCICE (apart from, of course, through the participating solvers themselves).

***

```cpp
if (interface.isActionRequired(actionWriteIterationCheckpoint())){
      interface.fulfilledAction(actionWriteIterationCheckpoint());
}
```

In case, the user wishes to write the current state of data, checkpoints can be written. One instance when checkpoints are needed is in case the mesh changes between time-steps.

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

The first line ensures that the solver copied the dataset `stresses` to the `vertexIDs`.
Then, `interface.advance(0.01);` causes three steps:
* Mapping of written data
* Exchange of data between the two solvers
* Mapping of exchanged data

dt is the timestep by which the solvers advance in time. Finally, the solver reads the data `displacements`.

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

Here, first the solver checks if convergence has been achieved in the implicit iterations. If not, then it reads the checkpoints and resumes iterations. If convergence has occured, the time-counter is incremented, and the old datasets are replaced with the new results. Please note, that an explicit convergence check is not required here because reading of the checkpoint is itself a check of convergence.

***

```cpp
interface.finalize();
```

Finally, after end of the simulation, `interface.finalize()` is called, which ensures that
* Communication channels are closed.
* Meshes and data are deallocated

***