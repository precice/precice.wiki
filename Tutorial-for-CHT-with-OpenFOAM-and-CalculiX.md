This tutorial describes how to run a conjugate heat transfer simulation with OpenFOAM and CalculiX. The files for this tutorial are located in [this repository](https://github.com/precice/tutorials) (directory `CHT/heat_exchanger`).

This tutorial is based on a [case](https://www.simscale.com/projects/cheunglucia/heat_exchanger_-_cht_simulation/) prepared with [SimScale](https://www.simscale.com/) by [Lucia Cheung Yau](https://github.com/ludcila) for her [Master's Thesis](https://www5.in.tum.de/pub/Cheung2016_Thesis.pdf). 

**Note:** Since the already prepared case contains mesh files of approx. 50MB in size, we host these files [outside of the repository](https://syncandshare.lrz.de/dl/fiSEQYXQPSzom624eKaBf7ZJ/CHT_BSF_CCX.zip) and you can download and extract them automatically in the appropriate locations by running the `Download_meshes` script. We plan to integrate the preparation part in this tutorial in the future.

You may also find [more tutorials on the wiki homepage](https://github.com/precice/precice/wiki), including a [simpler CHT tutorial with two OpenFOAM participants](https://github.com/precice/openfoam-adapter/wiki/Tutorial-for-CHT:-Flow-over-a-heated-plate).

## Case setup

This scenario consists of two fluid and one solid participant and represents a [shell-and-tube heat exchanger](https://en.wikipedia.org/wiki/Shell_and_tube_heat_exchanger). The geometry includes an (adiabatic) shell, in which an "inner fluid" flows. It enters from the top-right inlet and exits from the bottom-left, after getting redirected several times by baffles. The geometry also includes a set of tubes, in which an "outer fluid" flows from left to right. The two fluids enter in different temperatures and exchange heat through the (thick) solid walls of the tubes. This is a steady-state simulation and the flow is considered laminar.

![Shell-and-tube heat exchanger geometry](https://syncandshare.lrz.de/dl/fiUx9rkuDxYZRtVee4vQHRyr/heat_exchanger_geometry.png?inline)

We define the participants `Inner-Fluid`, `Solid`, and `Outer-Fluid` and two interfaces: one between the `Inner-Fluid` and `Solid` and one between the `Solid` and `Outer-Fluid`. Parallel-explicit coupling is used on both interfaces, with nearest-neighbor mapping. The participants can either be executed in serial, or in parallel.

![Heat exchanger: three participants](https://syncandshare.lrz.de/dl/fi2iwbpUMTK2ezcbFvbn5ahU/heat-exchanger_participants.png?inline)

## Used solvers

Fluid flow (both participants): **OpenFOAM**, solver buoyantSimpleFoam. This is a free solver for steady-state, buoyant, turbulent flow of compressible fluids for ventilation and heat transfer.

Heat transfer on the solid: **CalculiX**. This is a free three-dimensional finite element solver.

This tutorial is known to work with OpenFOAM 5.0 and CalculiX 2.13. OpenFOAM v1706 is also compatible, as well as CalculiX 2.12.

[OpenFOAM website](https://openfoam.org/) (variant from The OpenFOAM Foundation)

[OpenFOAM website](https://www.openfoam.com/) (variant from the ESI Group)

[CalculiX website](http://www.calculix.de/)

## Step 1: Install required software


For simulating the described case, the following software is necessary:

* [OpenFOAM](https://openfoam.org/version/5-0/): the package that provides the fluid solver. If you are using Ubuntu, [precompiled packages](https://openfoam.org/download/5-0-ubuntu/) are available.

* [CalculiX](http://www.dhondt.de/cgx_2.12.all.tar.bz2): the package that provides the solid solver. See the [building instructions](http://www.dhondt.de/cgx_2.12.INSTALL). We have also collected some [installation instructions for CalculiX](https://github.com/precice/calculix-adapter/wiki/Installation-instructions-for-CalculiX).

* [preCICE](https://github.com/precice/precice/wiki/Building): the coupling library.

After installing both solvers and preCICE, you need to [build the OpenFOAM adapter](https://github.com/precice/openfoam-adapter/wiki/Building) and the [CalculiX adapter for version 2.12](https://github.com/precice/calculix-adapter/tree/v2.12).

## Step 2: Setup solvers

As described in the beginning, after you download the tutorial files from the repository, you need to execute the script `./Download_meshes` to download some missing, bigger files. This needs to be done only once.

All the cases are already configured. If you want to learn more about the configuration, you may read the page [Solver configuration for CHT with OpenFOAM and CalculiX](https://github.com/precice/precice/wiki/Solver-configuration-for-CHT-with-OpenFOAM-and-CalculiX).

You may also refer to our [other tutorials](https://github.com/precice/precice/wiki) for more information.

The OpenFOAM cases include a `precice-adapter-config.yml` file in their directories. The CalculiX case requires the file `config.yml`, located in the parent directory, in which the configuration for the adapter of the Solid participant is provided.

All the participants require the `precice-config.xml` file. Since we provide both a serial and a parallel version of the tutorial, this is a link that points either to [precice-config_serial.xml](https://github.com/precice/tutorials/blob/master/CHT/heat_exchanger/buoyantSimpleFoam-CalculiX/precice-config_serial.xml) or to [precice-config_parallel.xml](https://github.com/precice/tutorials/blob/master/CHT/heat_exchanger/buoyantSimpleFoam-CalculiX/precice-config_parallel.xml), depending on which script is used to run the case. For more information about this file, see the [preCICE configuration page](https://github.com/precice/precice/wiki/Configuration).

## Step 3: Simulate

In order to run the coupled simulation, you can simply use the scripts `./Allrun` for a serial run, or `./Allrun_parallel` for a parallel run. Remember that before the first time you run the simulation, you need to download a few extra files using `./Download_meshes`.

The parallel version differs in the following way:
* It uses the `precice-config_parallel.xml` instead of the `precice-config_serial.xml`
* It decomposes the OpenFOAM cases before the run and reconstructs them after it
* It runs the OpenFOAM solvers with MPI (and the `-parallel` flag).

The simulation will need approximately one hour on a modern laptop to end (t=500). All the solvers' output is redirected to log files. In order to watch the progress of the simulation, you can use e.g. `tail -f Inner-Fluid.log` in another terminal.

Before repeating the simulation, you can use the `Allclean` script to clean-up any previous results and log files.

## Step 4: Visualize

After the first results are written (a new time directory will be created), you may visualize the results.

For the OpenFOAM results, you can use ParaView and open the allready-provided `Inner-Fluid.foam` and `Outer-Fluid.foam` files. If it is installed you may better use `paraFoam -case Inner-Fluid` and load the Outer-Fluid.foam through the ParaView menu. You can then group the two cases and visualize them together.

In case you run the fluid cases in parallel, you need to reconstruct them before being able to visualize them in ParaView. This can be done with the command `reconstructPar`, which is automatically executed at the end of the `Allrun_parallel`, if the simulation completed successfully.

Unfortunately, ParaView does not support CalculiX result files. You may see the results in CGX or convert them using 3rd-party tools.

![The heat exchanger with streamlines](https://syncandshare.lrz.de/dl/fi24QtGXwCtp3empnbh1sAkV/heat-exchanger_visualization.png?inline)

## Disclaimer

This offering is not approved or endorsed by OpenCFD Limited, producer and distributor of the OpenFOAM software via www.openfoam.com, and owner of the OPENFOAM® and OpenCFD® trade marks.