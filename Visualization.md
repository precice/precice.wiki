# Visualizing the results

Both solvers and preCICE itself output .vtk files which can be visualized in [paraView](https://www.paraview.org/).
Below is an animation of the SU2 output visualizing the deformation of the flap as well as the transient flow field.

[[images/animation.gif]]

The SU2 output files are called `flow_*****.vtk` where `*****` shows the time step. 
We see that the flap is bending under the pressure that builds up on its upstream surface, demonstrating reasonable physical behaviour. 

The displacement of the tip of the flap can be visualized by executing the script `plotDisplacement.sh`.
It uses [gnuplot](http://www.gnuplot.info/) to produce the following figure from the data in the Output folder:

[[images/displacement2.png]]
