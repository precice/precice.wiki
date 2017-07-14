# Tutorial for a coupled simulation with SU2 and CalculiX
This tutorial describes how to run a fluid-structure interaction simulation with SU2 and CalculiX. 
The files for this tutorial are located in [this repository](https://github.com/precice/tutorials).

## Case setup
In the following tutorial we model a compressible fluid flowing through a channel. 
In the channel, an elastic flap is fixed to the floor.
This flap oscillates due to the fluid pressure building up on its surface.
The setup is shown schematically here:

[[images/geometry.png]]

This test case is two-dimensional, but because CalculiX is written for three-dimensional simulations, we run a quasi-2D simulation with a constant width and only one cell in y-direction.
The fluid flow is simulated by solving the compressible Navier- Stokes equations for laminar viscous flow.
A constant velocity profile is assumed on the input on the left of the channel and on the walls no-slip conditions are prescribed.
More on the definition of the case and its parameters can be found in 
[Rusch2016](https://www5.in.tum.de/pub/Rusch2016_BA.pdf).

## Used Solvers
Flap deformation: **CalculiX**, a free three-dimensional finite element solver

[CalculiX website](http://www.calculix.de/)


Fluid flow: **SU2**, an open source  CFD solver developed at Stanford

[SU2 website](http://su2.stanford.edu/)

## Step 1: Install required software

For simulating the described case, the following software is necessary:

* [SU2](https://github.com/su2code/SU2/wiki/Installation): the CFD solver

* [CalculiX](http://www.dhondt.de/): the FEM solver

* [preCICE](https://github.com/precice/precice/wiki/Building): the coupling library

After a successful installation of SU2, CalculiX, and preCICE, the following adapters need to be installed.
They make the communication between the solvers and the coupling library possible.

* [SU2 adapter](https://github.com/precice/su2-adapter)

* [CalculiX adapter](https://github.com/precice/calculix-adapter)

## Step 2: Setup solvers 

* [Fluid simulation with SU2](SU2_setup)
* [FEM simulation with CalculiX](CalculiX_setup)
* [Coupled simulation with preCICE](preCICE_setup)

## Step 3: Simulate

[Coupled simulation](simulation)

## Step 4: Visualize
[Visualizing the results](Visualization)