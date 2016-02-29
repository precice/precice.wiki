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

This piece of code is responsible for distributing the domain with maximum uniformity among the processes. After the execution of this part of the code for each process, `chunkLength` holds the size of the domain that will be operated by this process, and `gridOffset` holds the index in the domain from which this domain begins.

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
fluidComputeSolution(rank, size, domainSize, chunkLength, kappa, tau, 1, 
        t, pressure, pressure_n, pressure, displacement, displacement_n, 
        velocity, velocity_n);
```

This is the actual solver step where the equations for the fluid region are solved. The details of the solver implementation can be found in [this](https://github.com/precice/elastictube1d/blob/master/FluidSolver_Parallel/fluidComputeSolution.cpp) file.

***
