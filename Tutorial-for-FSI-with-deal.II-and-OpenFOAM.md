These tutorial cases provide examples for fluid-structure interaction simulations with deal.II and OpenFOAM. The files for this tutorial can be found in the [tutorials repository](https://github.com/precice/tutorials/tree/master/FSI). The first section covers the [perpendicular flap](https://github.com/precice/precice/wiki/Tutorial-for-FSI-with-deal.II-and-OpenFOAM/#perpendicular-flap), while the second section the FSI3 similar [cylinder with a flap](https://github.com/precice/precice/wiki/Tutorial-for-FSI-with-deal.II-and-OpenFOAM/#cylinder-with-a-flap).
Note: These tutorial cases are available with a real 2D-FE mesh in deal.II (name ends with _2D) and a 3D-FE mesh, where the 3rd dimension is restricted (quasi 2D). The results and physics are the same, but the real 2D calculation is much faster and more efficient.

Specific information about each solver/adapter can be found in the [deal.II-adapter wiki](https://github.com/precice/dealii-adapter/wiki) and in the [OpenFOAM-adapter wiki](https://github.com/precice/openfoam-adapter). It is assumed that both adapters have been built successfully.

# Perpendicular Flap

In the following tutorial we model a fluid flowing through a channel. 
A solid, elastic flap is fixed to the floor of this channel.
The flap oscillates due to the fluid pressure building up on its surface.

## Case Setup

The setup is shown schematically here:

[[images/setupDrawing.png]]

The simulated flow domain is 6 units long (x) and 4 units tall (z). The flap is located at the center of the bottom (x=0) and is 1 unit tall (z), 0.1 units long (x), and 0.3 units wide (y).

The inflow velocity is 10 m/s (uniform) on the left boundary.
At the outlet, pressure is set to zero and velocity to `zeroGradient`.
The top, bottom and flap are walls with the `noslip` condition. 
This is a quasi-2D simulation, with one cell in width and empty conditions are imposed on the front and back.

On the structural side, the flap is clamped at the bottom. For all points, movement in z-direction and rotation about the x- and y-axis is prohibited. A 3D mesh is used for deal.II, although this is a 2D simulations, since a Finite Element discretization is coupled with a Finite Volume grid. Theoretically, it would be possible to use a real 2D mesh for this coupling, but it is not yet implemented. Have a look at the issue [precice/dealii-adapter#5](https://github.com/precice/dealii-adapter/issues/5) for more information.

## Running the Simulation
1. Preparation:
   To run the coupled simulation, copy the deal.II executable `coupled_elasto_dynamics` in the `Solid` folder.           For OpenFOAM: The name of your solver might differ, depending on your OpenFOAM version. Have a look in the `Fluid/system/controlDict` file and set the appropriate solver name.
2. Starting:
   We prepared a shell script to start the `Fluid` participant. Run
   ```
   ./runFluid
   ```
   to start OpenFOAM in serial or
   ```
   ./runFluid -parallel
   ```
   for a parallel run.
   The Solid participant is only designed for serial runs. Therefore, open another terminal, navigate to the simulation directory and execute the deal.II binary file by:
   ```
   ./Solid/coupled_elasto_dynamics ./Solid/parameters.prm
   ```
   It is important to start both solvers in the same directory.
## Postprocessing
After the simulation has finished, you can visualize your results using e.g. ParaView. Fluid results are in the OpenFOAM format and you may load the `Fluid.foam` file. Solid results are in VTK format and located in the `dealii_output` directory. If you want to plot both domains with ParaView, keep in mind that the deal.II solver we presented here writes results every few timesteps, while the OpenFOAM solver writes in reference to simulated time. For this reason, make sure that you use compatible write intervals. You may also need to convert the OpenFOAM results to VTK (with the command `foamToVTK`).

Apart from the usual result files, a watchpoint has been defined in the `precice-config.xml` file, which allows one to track coupling data at a specific point at the coupling interface. We chose the y-displacement of the flap tip:

![flap_tip](https://user-images.githubusercontent.com/33414590/58786669-62eb3780-85e8-11e9-81a0-5432c3e251c3.png)

Besides the obtained results of our coupled deal.II-OpenFOAM case, the graph shows reference data, which have been calculated with a geometrical nonlinear structural model. Here, it is easy to see, that our linear model is less accurate in high displacements.

# Cylinder with a Flap
This tutorial is based on the the cylinder with a flap benchmarking case from Turek and Hron [1].

## Case setup
The setup is shown schematically here:

[[images/FSI_OF_CCX/cylinderFlap.png]]

The flow in the domain is determined by a fixedValue velocity at the inlet (uniform). In the time interval [0-2] seconds, the inlet velocity is linearly increased from 0 to 2 m/s, leading to a Reynolds number of 200, where the diameter of the cylinder is used as the characteristic length scale.

Note that **the inflow condition is not parabolic**, in contrast to what specified at the original benchmarking case [1]. A parabolic inflow is easy to recreate, using for example the third-party package [swak4foam](https://openfoamwiki.net/index.php/Contrib/swak4Foam) that adds the [groovyBC](https://openfoamwiki.net/index.php/Contrib/groovyBC) boundary condition. These packages are **not** required for this tutorial.

## Running the Simulation
Running the simulation is the same procedure as described above and therefore not repeated here.

## Postprocessing
Visualizing simulation data is described above as well. Since this tutorial case originates from the FSI3 tutorial case, we defined a watchpoint at the flap tip and observed the perpendicular displacement. 

![fsi_3_comp](https://user-images.githubusercontent.com/33414590/58789906-882f7400-85ef-11e9-968a-082b33493f34.png)

The dashed lines illustrates the displacement amplitude of the reference data. It can be seen clearly that the linear structural mechanics overestimates the displacements, since the deformations are relatively large.

# References

[1]  S. Turek, J. Hron, M. Madlik, M. Razzaq, H. Wobker, and J. Acker. Numerical simulation and benchmarking of a monolithic multigrid solver for fluid-structure interaction problems with application to hemodynamics. In H.-J. Bungartz, M. Mehl, and M. Schäfer, editors, Fluid Structure Interaction II: Modelling, Simulation, Optimization, page 432. Springer Berlin Heidelberg, 2010.
