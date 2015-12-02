## Introduction

This tutorial explains the basic concepts of using PreCICE to couple two functionally-independent solvers to compute the solution to a Fluid-Structure Interaction problem. The test case is a simple one-dimensional flow through a deformable artery. [Click here] (Case Description) for a detailed description of the case.

PreCICE supports both serial and parallel solvers. This tutorial comprises of two parts - the first takes the user through the case solved using a serial implementation. This is followed by the parallel version of the solvers.

[Here](https://github.com/precice/Tube1D) is the link to the repository. Please clone the repository on your system. SCons is used for building the code. To build, open a terminal in the cloned directory, and run

`scons`

for the serial version, and

`scons parallel=on`

for the parallel version. You may need to define `PRECICE_ROOT` to point to the root directory of PreCICE on your system. This can be done by typing

`export PRECICE_ROOT="\path\to\PreCICE"`

If you installed PreCICE without PETSc support, build with:

`scons petsc=off` OR `scons petsc=off parallel=on`

depending on which version you desire.

## Serial Implementation

This section describes how PreCICE can be used to couple two serial solvers. We start off by understanding the configuration file.

### Configuration File

With the problem statement defined, the next task is to pick solvers for the solid and fluid domains, and couple them using PreCICE. The details of this coupling are specified to PreCICE through a Configuration File, found [here](https://github.com/precice/Tube1D/blob/master/ConfigurationFiles/precice_config_for_1D_solvers_serial). [Click here] (Configuration File (Serial)) for a detailed explanation of this configuration file.

### Solver APIs

We saw that the configuration file is responsible for defining how the two solvers interact with one another. But for each solver, an Application Programming Interface (API) is needed that defines the way it interacts with the PreCICE environment.

* [Click here] (Fluid Solver (Serial) API) for the Fluid Solver API explanation.
* The Structure Solver API is very similar to the other, the main difference being in the solver.

## Parallel Implementation

This section describes how PreCICE can be used to couple two parallel solvers. Parallelization has been realized using MPI. Please note, that the purpose of this tutorial is to showcase how PreCICE works for parallel solvers. Therefore, the code here has been parallelized trivially. 

The structure solver has no inherent nonlinearity in its equations. Since it doesn't solve a system of equations, each processor works on its section of the domain, and there is no communication required between processors. The fluid solver however, solves a system of equations and requires data to be communicated between processors. Here, the parallelization is trivial in the sense that, one "Master" process (#0) receives data from all processes, calls the nonlinear solver on the data, and sends the results back to the respective processes.

We first look through the changes needed in the Configuration file.

### Configuration File

For the parallel version, the configuration file needs some changes. [Click here] (Configuration File (Parallel)) for a detailed explanation of this configuration file. The file itself can be found [here](https://github.com/precice/Tube1D/blob/master/ConfigurationFiles/precice_config_for_parallel_1D_solvers_parallel).

### Solver APIs

The solver APIs for the two solvers need to be defined in a certain way for them to function correctly.

* [Click here] (Fluid Solver (Parallel) API) for the Fluid Solver API explanation for a parallel solver.
* The Structure Solver API is very similar to the other, the main difference being in the solver.
