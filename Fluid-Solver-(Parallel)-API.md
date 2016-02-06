PreCICE offers ease in communication, interpolation and numerical coupling between two separate solver implementations - each with its separate mesh, operations etc. We are taking a look at how PreCICE can be used to couple two parallel solvers. As a user, our first job was to define the configuration file `precice_config_for_1D_solvers_parallel.xml`. We now take a look at the implementations of the two participating solvers, starting with [`FluidSolver.cpp`](https://github.com/precice/Tube1D/blob/master/FluidSolver_Parallel/FluidSolver.cpp). The source code can be found [here](https://github.com/precice/Tube1D/tree/master/FluidSolver_Parallel).

Note, that the purpose of the solvers shown here is to illustrate the positioning and functions of PreCICE commands that are responsible for effective coupling; as a result, the solvers themselves are quite simple, and their parallelization is trivial. Of course, actual programs could be much more complex. 
Okay, let's begin!


***
```cpp
MPI_Init(&argc, &argv);
MPI_Comm_rank(MPI_COMM_WORLD, &rank);
MPI_Comm_size(MPI_COMM_WORLD, &size);
```

Here, we initialize the MPI environment, and get the rank of the process in `rank`. The total number of processors is stored in `size`. This is the only real difference concerning preCICE between the serial and parallel APIs.

***

For other changes to the API (concerning data distribution between processors), please see [here](Parallel Solver API (other details)).