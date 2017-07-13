# Visualizing the results

Both solvers and preCICE itself output .vtk files which can be visualized in [paraView](https://www.paraview.org/).
The SU2 output of this tutorial looks like this:

[[images/coupledSol.png]]

The SU2 output files are called `flow_*****.vtk` where `*****` shows the time step.
We see that the flap is bending under the pressure that builds up on its surface.
