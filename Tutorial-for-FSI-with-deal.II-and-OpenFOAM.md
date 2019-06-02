These tutorial cases provide examples for fluid-structure interaction simulations with deal.II and OpenFOAM. The files for this tutorial can be found in the [tutorials repository](https://github.com/precice/tutorials/tree/master/FSI). The upper section covers the [perpendicular flap](https://github.com/precice/precice/wiki/Tutorial-for-FSI-with-deal.II-and-OpenFOAM/#perpendicular-flap), the bottom section the FSI3 similar [cylinder with a flap](https://github.com/precice/precice/wiki/Tutorial-for-FSI-with-deal.II-and-OpenFOAM/#cylinder-with-a-flap).

Specific information about each solver/adapter can be found in the [deal.II-adapter wiki](https://github.com/precice/dealii-adapter/wiki) and the [OpenFOAM-adapter wiki](https://github.com/precice/openfoam-adapter). It is assumed, that both adapters have been built successfully.

# Perpendicular Flap

In the following tutorial we model a fluid flowing through a channel. 
A solid, elastic flap is fixed to the floor of this channel.
This flap oscillates due to the fluid pressure building up on its surface.

## Case Setup

The setup is shown schematically here:

[[images/setupDrawing.png]]

The simulated flow domain is 6 units long (x) and 4 units tall (z). The flap is located at the center of the bottom (x=0) and is 1 unit tall (z), 0.1 units long (x), and 0.3 units wide (y).

The inflow velocity is 10 m/s (uniform) on the left boundary.
At the outlet, pressure is set to zero and velocity to `zeroGradient`.
The top, bottom and flap are walls with the `noslip` condition. 
This is a quasi-2D simulation, with one cell in width and empty conditions are imposed on the front and back.

On the structural side, the flap is clamped at the bottom. For all points, movement in z-direction and rotation about the x- and y-axis is prohibited. A 3D mesh is used for deal.II, although this is a 2D simulations, since a Finite Element discretization is coupled with a Finite Volume grid. Theoretically, it would be possible to use a real 2D mesh for this coupling, but it is not yet implemented. Have a look at issue [precice/dealii-adapter#5](https://github.com/precice/dealii-adapter/issues/5) for more information.

## Running the Simulation

# Cylinder with a Flap