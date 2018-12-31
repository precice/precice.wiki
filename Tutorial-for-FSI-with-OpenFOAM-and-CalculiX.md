:construction: This page is under construction :construction:

This tutorial describes how to run a fluid-structure interaction simulation with OpenFOAM and CalculiX. The files for this tutorial can be found in the [tutorials repository](https://github.com/precice/tutorials/tree/master/FSI/) and are prepared for OpenFOAM v1806. See also our [notes on compatibility with OpenFOAM versions.](https://github.com/precice/openfoam-adapter/wiki/Notes-on-OpenFOAM)

Two cases are discussed here, both with a channel flow. In the first case, an elastic flap is attached perpendicularly to the flow. In the second case, the fluid flows around a cylinder and a horizontal flap downstream, making the flap oscillate.

You may also find [more tutorials on the preCICE wiki](https://github.com/precice/precice/wiki).

# Case setup

## Perpendicular flap

:construction: Add description

:construction: Add image

This is a quasi-2D simulation, with one cell in width and empty conditions are imposed on the front and back.

The inflow velocity is 10 m/s (uniform) on the left boundary.
At the outlet, pressure is set to zero and velocity to `zeroGradient`.
The top, bottom and flap are walls with the `noslip` condition.

On the structural side, the flap is clamped at the bottom. For all points, movement in z-direction and rotation about the x- and y-axis is prohibited.

## Cylinder with a flap

The setup for this tutorial is based on the the cylinder with a flap benchmarking case from Turek and Hron. [citation needed]

The flow in the domain is determined by a fixedValue at the inlet. From time [0-2] seconds, the flow speed is linearly increased to the a fixed value of 2m/s uniform inflow, leading to a Reynolds number of 200, where the cylinder diameter is used as the length scale. 

Note that the inflow condition is somewhat different from the parabolic inflow condition specified at the original benchmarking case. The inflow is easy to recreate, using for example the third-party package 'swak4foam' with 'groovyBC'.

# Used solvers

Fluid flow: **OpenFOAM**, solver pimpleFoam (pimpleDyMFoam in older versions). This is a free transient solver for incompressible, turbulent flow of Newtonian fluids on a moving mesh. See the OpenFOAM website for more: [ESI Group variant](https://www.openfoam.com/), [The OpenFOAM Foundation variant](https://openfoam.org/). See also our [notes on compatibility with OpenFOAM versions.](https://github.com/precice/openfoam-adapter/wiki/Notes-on-OpenFOAM)

Structure deformation: **CalculiX**, a free three-dimensional finite element solver for structural deformation. See the [CalculiX website](http://www.calculix.de/) for more.

# Step 1: Install required software

For simulating the described case, the following software is necessary:

* [OpenFOAM](https://www.openfoam.com/releases/openfoam-v1806/): the package that provides the fluid solver. Using OpenFOAM under Docker is **not** recommended in this case, because you would need to build CalculiX and preCICE inside the same container. So better build OpenFOAM on your Linux machine or look for packages for your distribution. (:construction: Add more details later)

* [CalculiX](http://www.dhondt.de/cgx_2.13.all.tar.bz2): the package that provides the solid solver. See the [building instructions](http://www.dhondt.de/cgx_2.13.INSTALL). You also need CGX to be installed and executable as `cgx`. If you have it installed as e.g. `cgx_2.13`, adjust the run scripts or create an alias/link to it.

* [preCICE](https://github.com/precice/precice/wiki/Building): the coupling library.

After installing both solvers and preCICE, you need to [build the OpenFOAM adapter](https://github.com/precice/openfoam-adapter/wiki/Building) and the [CalculiX adapter for version 2.13](https://github.com/precice/calculix-adapter/). We have also collected some [installation instructions for CalculiX](https://github.com/precice/calculix-adapter/wiki/Installation-instructions-for-CalculiX).

# Step 2: Setup solvers

# Step 3: Simulate

:construction: 

In both scenarios, try adapting the inlet velocity (file `Fluid/0.orig/U`), or the fluid density and viscosity (file `Fluid/constant/transportProperties`). You may also experiment with the Young's modulus and the material density (file `Solid/flap.inp`).

# Step 4: Visualize