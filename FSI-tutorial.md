# Tutorial for a coupled simulation with SU2 and CalculiX

**New:** You may now [try this tutorial in your browser](http://run.precice.org/). Please give us your feedback!

This tutorial describes how to run a fluid-structure interaction simulation with SU2 (compressible) and CalculiX. 
The files for this tutorial are located in [this repository](https://github.com/precice/tutorials).

You may also find [more tutorials on the wiki homepage](https://github.com/precice/precice/wiki).

## Case setup
In the following tutorial we model a fluid flowing through a channel. 
A solid, elastic flap is fixed to the floor of this channel.
This flap oscillates due to the fluid pressure building up on its surface.
The setup is shown schematically here:

[[images/setupDrawing.png]]

The simulated flow domain is 6 units long (x) and 4 units tall (z). The flap is located at the center of the bottom (x=0, in contrast to the figure) and is 1 unit tall (z), 0.1 units long (x), and 0.3 units wide (y).

This test case is two-dimensional, but because CalculiX is written for three-dimensional simulations, we run a quasi-2D simulation with three dimensional meshes with only one cell in y-direction.
The fluid flow is simulated by solving the Euler equations with SU2 and for the displacement of the flap we use the Finite Element solver CalculiX.
The flow is driven by a prescribed pressure difference from the inlet on the left to the outlet on the right.
On the walls and the surface of the flap free-slip boundary conditions are set.


## Used Solvers
Flap deformation: **CalculiX**, a free three-dimensional finite element solver for structural deformation

[CalculiX website](http://www.calculix.de/)


Fluid flow: **SU2**, an open source CFD solver developed at Stanford

[SU2 website](https://su2code.github.io/)

## Step 1: Install required software

For simulating the described case, the solvers Calculix and SU2 as well as the coupling library preCICE have to be installed.

* Installation instructions for SU2 and CalculiX can be found on [SU2 adapter](https://github.com/precice/su2-adapter) and [CalculiX adapter](https://github.com/precice/calculix-adapter). Please follow the instructions provided there to install SU2 and Calculix.  We have also collected some [installation instructions for CalculiX](https://github.com/precice/calculix-adapter/wiki/Installation-instructions-for-CalculiX).

* Build preCICE as described [here](https://github.com/precice/precice/wiki/Building).

* Don't forget to also build the SU2 and Calculix adapters. Like explained on [SU2 adapter](https://github.com/precice/su2-adapter) and [CalculiX adapter](https://github.com/precice/calculix-adapter).

## Step 2: Setup solvers 

The simulation setup is done by setting the configuration parameters for the fluid and the solid solver

* [Fluid simulation with SU2](SU2_setup)
* [FEM simulation with CalculiX](CalculiX_setup),

and afterwards set the coupling parameters for preCICE

* [Coupled simulation with preCICE](preCICE_setup).

## Step 3: Simulate

After everything is set up we can start the 
[coupled simulation](simulation) either with SU2 being executed in serial (with one process) or in parallel (using several processes).

## Step 4: Visualize
As a post processing step we [visualize](Visualization) the flow output and plot the flap displacement over time.