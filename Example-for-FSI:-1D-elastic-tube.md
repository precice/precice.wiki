[[images/tubeModel.png]]  
Figure from *Mehl, M., Uekermann, B., Bijl, H., et al. (2016). Parallel coupling numerics for partitioned fluid-structure interaction simulations.*

[[images/tube.gif]]  
Visualization of the 1D elastic tube: The color indicates pressure, the displacements are scaled.

## Introduction

This tutorial explains the basic concepts of using preCICE to couple two functionally-independent solvers to compute the solution of a Fluid-Structure Interaction problem. This example case is a simple one-dimensional flow through a deformable artery. Read more details in the [case description](https://github.com/precice/precice/wiki/1D-elastic-tube:-Case-Description) page. In the following, we refer to this example case as *1D elastic tube*.

You can find [more tutorials on the wiki homepage](https://github.com/precice/precice/wiki).

## Building

Get the [tutorial source code](https://github.com/precice/elastictube1d). Please follow the [building instructions](https://github.com/precice/precice/wiki/Building-the-1D-elastic-tube-example).

## Configuration file

There is one configuration file for serial runs and one configuration file for parallel execution. These configuration files specify the interfaces, the mapping, the coupling scheme and other details of the coupling. See the section on [configuration of preCICE](https://github.com/precice/precice/wiki/Basic-Configuration) to learn more about the preCICE configuration file.

## Running

In order to run the case and visualize the results, see [these instructions](https://github.com/precice/precice/wiki/Running-the-1D-elastic-tube-example).

***

If you prefer Python you can also try the [example using the Python API](https://github.com/precice/precice/wiki/1D-elastic-tube-using-the-Python-API).

***

On the [action configuration page](https://github.com/precice/precice/wiki/Actions-Configuration#python-callback-interface), we show how to combine this case with user-defined callback Python scripts to, for example, ramp up the forces during the first timesteps.