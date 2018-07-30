[[images/tubeModel.png]]  
Figure from *Mehl, M., Uekermann, B., Bijl, H., et al. (2016). Parallel coupling numerics for partitioned fluid-structure interaction simulations.*

[[images/tube.gif]]  
Visualization of the elastic tube: The color indicates pressure, the displacements are scaled.

## Introduction

This tutorial explains the basic concepts of using preCICE to couple two functionally-independent solvers to compute the solution of a Fluid-Structure Interaction problem. This example case is a simple one-dimensional flow through a deformable artery. Read more details in the [case description](Case-Description) page.

Get the [tutorial source code](https://github.com/precice/elastictube1d). Please follow the [building instructions](https://github.com/precice/precice/wiki/Running-the-coupled-1D-FSI-simulation).

You may also find [more tutorials on the wiki homepage](https://github.com/precice/precice/wiki).

## Configuration file

Both solvers are using the same preCICE configuration file, which specifies the interfaces, the mapping, the coupling scheme and other details of the coupling. See the [section on configuration](https://github.com/precice/precice/wiki#3-configuration-of-precice) for more details. There is one configuration file for serial runs and one configuration file for parallel execution.