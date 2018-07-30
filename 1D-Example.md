[[images/tubeModel.png]]  
Figure from *Mehl, M., Uekermann, B., Bijl, H., et al. (2016). Parallel coupling numerics for partitioned fluid-structure interaction simulations.*

[[images/tube.gif]]  
Visualization of the elastic tube: The color indicates pressure, the displacements are scaled.

## Introduction

This tutorial explains the basic concepts of using preCICE to couple two functionally-independent solvers to compute the solution of a Fluid-Structure Interaction problem. This example case is a simple one-dimensional flow through a deformable artery. Read more details in the [case description](Case-Description) page.

Get the [tutorial source code](https://github.com/precice/elastictube1d). Please follow the [building instructions](https://github.com/precice/precice/wiki/Running-the-coupled-1D-FSI-simulation).

You may also find [more tutorials on the wiki homepage](https://github.com/precice/precice/wiki).

## Serial implementation

This section describes how preCICE can be used to couple two serial solvers. We start off by understanding the configuration file and then we describe how the solvers can access preCICE.

### Configuration file

Both solvers are using the same preCICE configuration file, which specifies the interfaces, the mapping, the coupling scheme and other details of the coupling. Read the [description of the configuration file (serial)](Configuration-File-Serial) for more.

### Solvers' source code and preCICE API

In this tutorial, we are using two example fluid and structure solvers. As we describe in the [Fluid Solver source code explanation](Fluid-Solver-Serial-API), only a few additional lines of code (calls to the preCICE API) are needed in order to prepare a solver for coupling. The [Structure solver](Structure-Solver-Serial-API) is very similar to the Fluid one.

## Parallel implementation

This section describes how preCICE can be used to couple two parallel solvers, running with MPI. The parallel solvers themselves are not of our interest - they are based on a trivial inefficient parallelization.  

The structure solver has no inherent nonlinearity in its equations. Since it doesn't solve a system of equations, each processor works on its part of the domain, and there is no communication required between processors. The fluid solver however, solves a system of equations and requires data to be communicated between processors. Here, the parallelization is trivial in the sense that, one "Master" process (rank 0) receives data from all processes, calls the nonlinear solver on the data, and sends the results back to the respective processes.

All the necessary changes in the configuration file and in the solver/adapter's source code, are described in the page [Changes for Parallel Solvers](Changes-for-Parallel-Solvers).