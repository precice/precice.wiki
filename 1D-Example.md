## Introduction

This tutorial explains the basic concepts of using preCICE to couple two functionally-independent solvers to compute the solution to a Fluid-Structure Interaction problem. The test case is a simple one-dimensional flow through a deformable artery. [Click here] (Case Description) for a detailed description of the case.

The code for the tutorial is hosted [here](https://github.com/precice/elastictube1d). Please clone and follow the build descriptions as written in the readme. 

## Serial Implementation

This section describes how preCICE can be used to couple two serial solvers. We start off by understanding the configuration file.

### Configuration File

With the problem statement defined, the next task is to pick solvers for the solid and fluid domains, and couple them using preCICE. The details of this coupling are specified to preCICE through a Configuration File. [Click here] (Configuration File (Serial)) for a detailed explanation of this configuration file.

### Solver APIs

We saw that the configuration file is responsible for defining how the two solvers interact with one another. Now, each solver has to incorporate the Application Programming Interface (API) of preCICE.

* [Click here] (Fluid Solver (Serial) API) for the Fluid Solver API explanation.
* The Structure Solver API is very similar to the other, the main difference being in the solver.

## Parallel Implementation

This section describes how preCICE can be used to couple two parallel solvers. Parallelization has been realized using MPI. Please note, that the purpose of this tutorial is to showcase how preCICE works for parallel solvers. Therefore, the code here has been parallelized trivially. 

The structure solver has no inherent nonlinearity in its equations. Since it doesn't solve a system of equations, each processor works on its section of the domain, and there is no communication required between processors. The fluid solver however, solves a system of equations and requires data to be communicated between processors. Here, the parallelization is trivial in the sense that, one "Master" process (#0) receives data from all processes, calls the nonlinear solver on the data, and sends the results back to the respective processes.

We first look through the changes needed in the Configuration file.

### Configuration File

For the parallel version, the configuration file needs some changes. [Click here] (Configuration File (Parallel)) for a detailed explanation of this configuration file.

### Solver APIs

The solver APIs for the two solvers need to be defined in a certain way for them to function correctly.

* [Click here] (Fluid Solver (Parallel) API) for the Fluid Solver API explanation for a parallel solver.
* The Structure Solver API is very similar to the other, the main difference being in the solver.

## Running the tutorial on SuperMUC

In order to compile the tutorial on SuperMUC, please follow these steps: 
* Install preCICE on SuperMUC. Follow the instructions given [here](SuperMUC).
* Run the following bash commands:

```cpp
module unload poe
module unload mpi.ibm
module load boost/1.58_gcc
module load python
module load mpi.intel
module load gcc/4.8
module load scons
module load mkl
```

* Edit the `PRECICE_ROOT` environment variable to the preCICE root directory.
* Run the `scons` command with the tag `supermuc=on` and `boost_inst=on`, and with other options as explained before.
* Change the `network` option in the config files to `ib0` before running the case.