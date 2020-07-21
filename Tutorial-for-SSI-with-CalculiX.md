This tutorial describes how to run a structure-structure interaction simulation with CalculiX running on both sides. Necessary files can be found in [this repository](https://github.com/precice/tutorials/tree/master/SSI/).

## Case setup

We have a rectangular linear elastic beam of dimensions 1 x 1 x 8 m, divided in two subdomains by a splitting plane at z = 6 m. This plane corresponds to the coupling surface. Both ends of the beam (z = 0 and z = 8 m) are fixed. A mechanical load F = -0.001 N is applied constantly along the y-axis onto a small set of nodes near the end of the beam. These boundary conditions can be seen in the input files `beam<x>.inp`. Initial conditions are zero both for position and velocity. Other parameters can be found and customized in the `.inp` files.

[[images/SSI_CCX/beam_setup.png]]

## Used solvers

**CalculiX**, a free three-dimensional finite element solver for structural mechanics. See the [CalculiX website](http://www.calculix.de/) for more.

## Step 1: Install required software

For simulating the described case, the following software is necessary:

- [preCICE](https://github.com/precice/precice/wiki/Get-preCICE): the coupling library.
- [CalculiX](https://github.com/precice/calculix-adapter/wiki/Installation-instructions-for-CalculiX): the package that provides the solid solver. You also need CGX to be installed and executable as `cgx` (for example, on Ubuntu, installing the `calculix-cgx` package). You may need to adjust the run scripts or create an alias/link to the cgx executable. In case CGX is waiting for input, see [this issue](https://github.com/precice/tutorials/issues/43).
- [CalculiX adapter](https://github.com/precice/calculix-adapter/wiki/Building-the-Adapter)

## Step 2: Setup solvers

The repository already contains configuration and mesh files, so that the simulation is ready to run. To learn more about configuration, you may read the [CalculiX setup](https://github.com/precice/precice/wiki/CalculiX_setup) page of the [FSI tutorial with SU2 and CalculiX](https://github.com/precice/precice/wiki/FSI-tutorial).

## Step 3: Simulate

You can start the simulation by running the script `./runTutorial.sh`. You will see both participants of the simulation running simultaneously. Log files and results are generated in the working directory. 

## Step 4: Visualize

To see an animated visualization of the results, you can run the script `./visualize.py`. It joins the `*.frd` output files of both participants to form a new file with the entire beam. Then, it calls `cgx`, since CalculiX results can only be visualized with this graphic tool. If you want to use e.g. Paraview, you may use converting tools.

[[images/SSI_CCX/beam_results.png]]

You can open result files directly with `cgx` with the command `cgx beam1.frd`, for instance.
