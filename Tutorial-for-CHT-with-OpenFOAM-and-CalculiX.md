This tutorial describes how to run a conjugate heat transfer simulation with OpenFOAM and CalculiX. The files for this tutorial are located in [this repository](https://github.com/precice/tutorials) (directory `CHT/heat_exchanger`).

This tutorial is currently under construction and further improvement (February 2018). It is currently based on a [case](https://www.simscale.com/projects/cheunglucia/heat_exchanger_-_cht_simulation/) prepared with [SimScale](https://www.simscale.com/) by [Lucia Cheung Yau](https://github.com/ludcila) for her [Master's Thesis](https://www5.in.tum.de/pub/Cheung2016_Thesis.pdf). 

**Note:** Since the already prepared case contains mesh files of approx. 50MB in size, we host these files [outside of the repository](https://syncandshare.lrz.de/dl/fiSEQYXQPSzom624eKaBf7ZJ/CHT_BSF_CCX.zip) and you can download and extract them automatically in the appropriate locations by running the `Download_meshes` script. We plan to integrate the preparation part in this tutorial in the future.

You may also find [more tutorials on the wiki homepage](https://github.com/precice/precice/wiki), including a [simpler CHT tutorial with two OpenFOAM participants](https://github.com/precice/openfoam-adapter/wiki/Tutorial-for-CHT:-Flow-over-a-heated-plate).

## Case setup

This scenario consists of two fluid and one solid participant and represents a [shell-and-tube heat exchanger](https://en.wikipedia.org/wiki/Shell_and_tube_heat_exchanger). The geometry includes an (adiabatic) shell, in which an "inner fluid" flows. It enters from the top-right inlet and exits from the bottom-left, after getting redirected several times by baffles. The geometry also includes a set of tubes, in which an "outer fluid" flows from left to right. The two fluids enter in different temperatures and exchange heat through the (thick) solid walls of the tubes. This is a steady-state simulation and the flow is considered laminar.

(an image of the geometry will soon be inserted here)

(an overview image will soon be inserted here)

We define the participants `Inner-Fluid`, `Solid`, and `Outer-Fluid` and two interfaces: one between the `Inner-Fluid` and `Solid` and one between the `Solid` and `Outer-Fluid`. Parallel-explicit coupling is used on both interfaces, with nearest-neighbor mapping. The participants can either be executed in serial, or in parallel.

(an image showing the three participants and the interfaces will soon be inserted here)

## Used solvers

Fluid flow (both participants): **OpenFOAM**, solver buoyantSimpleFoam. This is a free solver for steady-state, buoyant, turbulent flow of compressible fluids for ventilation and heat transfer.

Heat transfer on the solid: **CalculiX**. This is a free three-dimensional finite element solver.

This tutorial is prepared for OpenFOAM 5.0 and CalculiX 2.12. OpenFOAM v1706 is also compatible.

[OpenFOAM website](https://openfoam.org/) (variant from The OpenFOAM Foundation)

[OpenFOAM website](https://www.openfoam.com/) (variant from the ESI Group)

[CalculiX website](http://www.calculix.de/)

## Step 1: Install required software


For simulating the described case, the following software is necessary:

* [OpenFOAM](https://openfoam.org/version/5-0/): the package that provides the fluid solver. If you are using Ubuntu, [precompiled packages](https://openfoam.org/download/5-0-ubuntu/) are available.

* [CalculiX](http://www.dhondt.de/cgx_2.12.all.tar.bz2): the package that provides the solid solver. See the [building instructions](http://www.dhondt.de/cgx_2.12.INSTALL).

* [preCICE](https://github.com/precice/precice/wiki/Building): the coupling library.

After installing both solvers and preCICE, you need to [build the OpenFOAM adapter](https://github.com/precice/openfoam-adapter/wiki/Building) and the [CalculiX adapter for version 2.12](https://github.com/precice/calculix-adapter/tree/v2.12).

## Step 2: Setup solvers

## Step 3: Simulate

## Step 4: Visualize
