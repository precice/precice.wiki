# Visualizing the results

Both solvers and preCICE itself output .vtk files which can be visualized in [paraView](https://www.paraview.org/).
The SU2 output below provides visualization of horizontal velocity profile, during right most bending of the flap, left most of the flap, and the condition of the flap on the last iteration, after 4.0 seconds or 400 iterations.

[[images/right.png]]

[[images/left.png]]

[[images/last.png]]

[[images/animation.gif]]

The SU2 output files are called `flow_*****.vtk` where `*****` shows the time step. 
We see that the flap is bending under the pressure that builds up on its surface and fluctuates accordingly, demonstrating reasonable physical behaviour. 

The displacement of the top of the flap can be visualized by executing the script `plotDisplacement.sh`.
It uses [gnuplot](http://www.gnuplot.info/) to produce the following figure from the data in the Output folder:
[[images/displacement2.png]]
