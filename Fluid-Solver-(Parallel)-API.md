**--PAGE UNDER CONSTRUCTION--**

PreCICE offers ease in communication, interpolation and numerical coupling between two separate solver implementations - each with its separate mesh, operations etc. We are taking a look at how PreCICE can be used to couple two parallel solvers. As a user, our first job was to define the configuration file `precice_config_for_1D_solvers_parallel.xml`. We now take a look at the implementations of the two participating solvers, starting with [`FluidSolver.cpp`](https://github.com/precice/Tube1D/blob/master/FluidSolver_Parallel/FluidSolver.cpp). The source code can be found [here](https://github.com/precice/Tube1D/tree/master/FluidSolver_Parallel).

Note, that the purpose of the solvers shown here is to illustrate the positioning and functions of PreCICE commands that are responsible for effective coupling; as a result, the solvers themselves are quite simple, and their parallelization is trivial. Of course, actual programs could be much more complex. 
Okay, let's begin!

***

```cpp
std::cout << "Starting Fluid Solver..." << std::endl;
if ( argc != 5 )
{
	std::cout << std::endl;
	std::cout << "Fluid: Usage: mpiexec -np <#procs> " << argv[0] 
                << " <configurationFileName> <N> <tau> <kappa>" << std::endl;
	std::cout << std::endl;
	std::cout << "N:     Number of mesh elements, needs to be equal for" 
                << " fluid and structure solver." << std::endl;
	std::cout << "tau:   Dimensionless time step size." << std::endl;
	std::cout << "kappa: Dimensionless structural stiffness." << std::endl;

	return -1;
}

domainSize = atoi(argv[2]);
tau =        atof(argv[3]);
kappa =      atof(argv[4]);

```

After successful compilation, the `fluid_solver` program requires as input 5 inputs:

* This the number of MPI processes you wish to run this program with.
* Name of the configuration file - this must be the same configuration file that was defined previously.
* The number of mesh elements, which in our example must be equal for both solvers (this is specific to this example only!).
* The dimensionless step-size (see the [problem definition document] (Case_Description)).
* The dimensionless structural stiffness.

This snippet ensures, that the program terminates if the right number of arguments are not provided, else they are read into the respective variables.

***
```cpp
MPI_Init(&argc, &argv);
MPI_Comm_rank(MPI_COMM_WORLD, &rank);
MPI_Comm_size(MPI_COMM_WORLD, &size);
```

Here, we initialize the MPI environment, and get the rank of the process in `rank`. The total number of processors is stored in `size`.

***
```cpp
if ((domainSize+1) % size == 0) {
    chunkLength = (domainSize+1)/size;
    gridOffset = rank * chunkLength;
} else if (rank < (domainSize+1) % size) {
    chunkLength = (domainSize+1)/size + 1;
    gridOffset = rank * chunkLength;
} else {
    chunkLength = (domainSize+1)/size;
    gridOffset = ((domainSize+1) % size) * ((domainSize+1)/size + 1) 
             + (rank - ((domainSize+1) % size)) * (domainSize+1)/size;
}
```

This piece of code is responsible for distributing the domain with maximum uniformity among the processes. After the execution of this part of the code for each process, `chunkLength` holds the size of the domain that will be operated by this process, and `gridOffset` holds the index in the domain from this this domain begins.

For example, if `chunkLength` is 20, and `gridOffset` is 80, then the process works on the domain indices `80` to `99`.

***

```cpp
std::string solverName = "FLUID";
SolverInterface interface(solverName, rank, size);
interface.configure(configFileName);
```

It is important to use the same name for the participant solver as the one used in the configuration file. Using this `solverName`, PreCICE creates a `SolverInterface` instance called `interface`. All PreCICE-related tasks are done through this interface. With this `interface` object, we configure the participant based on the parameters specified in `configFileName`.


***

```cpp
int dimensions = interface.getDimensions();
double *pressure, *pressure_n; 
double *displacement, *displacement_n;
double *velocity, *velocity_n, *grid;

pressure       = new double[chunkLength];
pressure_n     = new double[chunkLength];
displacement   = new double[chunkLength];
displacement_n = new double[chunkLength];
velocity       = new double[chunkLength];
velocity_n     = new double[chunkLength];
grid           = new double[dimensions * chunkLength];

for (int i = 0; i < chunkLength; i++) {
    pressure[i] = 0.0;
    pressure_n[i] = 0.0;
    displacement[i] = 1.0;
    displacement_n[i] = 1.0;
    velocity[i] = 1.0 / kappa;
    velocity_n[i] = 1.0 / kappa;
    for (int j = 0; j < dimensions; j++) {
	grid[i*dimensions + j] = j == 0 ? gridOffset + (double)i : 0.0;
    }
}
```

This section of the API declares and initializes all variables used in the fluid solver and their temporary buffers, namely `velocity`, `pressure` and `displacement`. 

Here, we also create the `grid`, which has to be at least 2-dimensional by definition for PreCICE. The `grid` of a process holds the indices of the domain it works on. Since our case is 1D and the grid for PreCICE has to be at least 2D, we assign every j-th entry to be zero.

For example, for our 1D case, for `dimensions = 2`, the grid looks as follows:
```
+------+------+------+------+------+------+------+------+------+---
|      |      |      |      |      |      |      |      |      | ..
|      |      |      |      |      |      |      |      |      |
+------+------+------+------+------+------+------+------+------+---
  dim0   dim1   dim0   dim1   dim0   dim1   dim0   dim1    ..  

|<- point-0 ->|<- point-1 ->|<- point-2 ->|<- point-3 ->|<- point..
```

And for our 1D case, for `dimensions = 3`, the grid looks would be as follows:
```
+------+------+------+------+------+------+------+------+------+---
|      |      |      |      |      |      |      |      |      | ..
|      |      |      |      |      |      |      |      |      |
+------+------+------+------+------+------+------+------+------+---
  dim0   dim1   dim2   dim0   dim1   dim2   dim0   dim1   dim2  

|<----- point-0 ---->|<----- point-1 ---->|<----- point-2 ---->|<--..
```

***

```cpp
int meshID = interface.getMeshID("Fluid_Nodes");
int pressureID = interface.getDataID("pressure", meshID);
int displacementID = interface.getDataID("displacement", meshID);
```

These lines basically ask the `interface` object to provide IDs to the mesh and the data on it.

***

```cpp
vertexIDs = new int[chunkLength];
interface.setMeshVertices(meshID, chunkLength, grid, vertexIDs);
```

These lines declare the actual wet surface of the fluid solver. The function `setMeshVertices(..)` ensures that PreCICE associates `vertexIDs` with `grid`. Here, the inputs are: `meshID` (the ID of the fluid mesh), `chunkLength` (the number of elements), and `grid` (the grid used by the fluid solver). The output is stored in vertexIDs, which basically represents the wet-surface between the solid and fluid domains. In this API, `vertexIDs` belongs to `FLUID`.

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
    interface.writeBlockScalarData(pressureID, chunkLength, 
                                   vertexIDs, pressure);
    interface.fulfilledAction(actionWriteInitialData());
}
```

PreCICE uses actions to check if a particular task needs to be done at that moment. It consists of the following steps: 
* Provide a string that describes the action to be checked - in this case it is `actionWriteInitialData()` i.e., the action of writing initial data
* This string is sent as argument to the funtion `isActionRequired(..)`. This function returns `true` if the action needs to be performed.
* If `true`, we perform the necessary task(s) - here, the `pressure` data is written to `vertexIDs`.
* PreCICE is then informed, that the action has been performed, using `fulfilledAction(..)`.

This piece of code checks if the initial data needs to be written. If yes, it writes that data from the details given as input. The function writeBlockScalarData(..) takes as input `pressureID` (ID of the data to be written), `chunkLength` (the number of elements), `vertexIDs` (wet-surface of `FLUID`, the data is written to this), and `pressure` (the data source).

***

```cpp
interface.initializeData();
```

In the previous step, the solvers had (if enabled) written the initial data. Therefore, after successfully finishing that step, the solvers exchange this data and initialize their data values. Note that, `initialize()` must have been called successfully for this statement to be executed.
Note, that although this function is optional, there is no harm in calling it even if it is not required - PreCICE recognizes that there is no initialization required (from the XML configuration file).

***

```cpp
if (interface.isReadDataAvailable()) {
    interface.readBlockScalarData(displacementID, chunkLength, 
                                  vertexIDs, displacement);
}
```

This action code checks if there is initial data available to be read. If yes, it reads that data into the dataset with the appropriate ID. In our example, for the `FLUID` solver, `displacement` is read.

***

```cpp
while (interface.isCouplingOngoing()){
}
```

The main execution occurs in this block, and it is executed until the simulation still needs to run (end of time-step etc.). This statement allows the simulation to be steered through PreCICE (apart from, of course, through the participating solvers themselves).

***

```cpp
int convergenceCounter = 0;
```

The `convergenceCounter` keeps track of the number of iterations required for the fluid solver to converge for each time-step.

***

```cpp
if (interface.isActionRequired(actionWriteIterationCheckpoint())){
      interface.fulfilledAction(actionWriteIterationCheckpoint());
}
```

In case, the user wishes to write the current state of data, checkpoints can be written. One instance when checkpoints are needed is in case the mesh changes between time-steps.

***

```cpp
fluidComputeSolution(rank, size, domainSize, chunkLength, kappa, tau, 1, 
        t, pressure, pressure_n, pressure, displacement, displacement_n, 
        velocity, velocity_n);
```

This is the actual solver step where the equations for the fluid region are solved. The details of the solver implementation can be found in [this](https://github.com/precice/Tube1D/blob/master/FluidSolver_Parallel/fluidComputeSolution.cpp) file.

***

```cpp
interface.writeBlockScalarData(pressureID, chunkLength, vertexIDs, pressure);
interface.advance(dt);
interface.readBlockScalarData(displacementID, chunkLength, vertexIDs, displacement);
```

The first line ensures that the solver copied the dataset `pressure` to the `vertexIDs`.
Then, `interface.advance(dt);` causes three steps:
* Mapping of written data
* Exchange of data between the two solvers
* Mapping of exchanged data

dt is the time-step by which the solvers advance in time. Finally, the solver reads the data `displacement`.

***

```cpp
if (interface.isActionRequired(actionReadIterationCheckpoint())) {
    interface.fulfilledAction(actionReadIterationCheckpoint());
    convergenceCounter++;
} else {
    std::cout << "Fluid" << rank << ": CONVERGED in " 
            << convergenceCounter << " iterations." << std::endl;
    t += dt;
    for (int i = 0; i < chunkLength; i++) {
	pressure_n[i] = pressure[i];
        velocity_n[i] = velocity[i];
        displacement_n[i] = displacement[i];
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