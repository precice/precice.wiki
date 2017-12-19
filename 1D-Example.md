![Overview of the example]( https://github.com/precice/precice.github.io/raw/master/assets/tutorials/FSI_1D_example.png )

## Introduction

This tutorial explains the basic concepts of using preCICE to couple two functionally-independent solvers to compute the solution to a Fluid-Structure Interaction problem. The test case is a simple one-dimensional flow through a deformable artery. Read more details in the [case decsription](Case-Description) page.

The [tutorial source code](https://github.com/precice/elastictube1d) is hosted in a separate repository. Please clone and follow the build descriptions as written in the readme. 

## Serial Implementation

This section describes how preCICE can be used to couple two serial solvers. We start off by understanding the configuration file.

### Configuration File

With the problem statement defined, the next task is to pick solvers for the solid and fluid domains, and couple them using preCICE. The details of this coupling are specified to preCICE through a configuration file:  [Description of the configuration file (serial)](Configuration-File-Serial).

### Solver source code and preCICE API

We saw that the configuration file is responsible for defining how the two solvers interact with one another. Now, each solver has to incorporate a few calls to the Application Programming Interface (API) of preCICE.

* [Fluid Solver source code explanation](Fluid-Solver-Serial-API): using the preCICE API for serial solvers
* The way that the Structure Solver uses the preCICE API is very similar to the one of the Fluid Solver.

## Parallel Implementation

This section describes how preCICE can be used to couple two parallel solvers, running with MPI. The purpose of this part is to showcase how preCICE works for parallel solvers. The parallel solvers themselves are not of our interest - they are based on a trivial inefficient parallelization.  

The structure solver has no inherent nonlinearity in its equations. Since it doesn't solve a system of equations, each processor works on its section of the domain, and there is no communication required between processors. The fluid solver however, solves a system of equations and requires data to be communicated between processors. Here, the parallelization is trivial in the sense that, one "Master" process (#0) receives data from all processes, calls the nonlinear solver on the data, and sends the results back to the respective processes.

All necessary changes in the configuration file and in the solver/adapter's source code, are described in the page [Changes for Parallel Solvers](Changes-for-Parallel-Solvers).