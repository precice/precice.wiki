## Background

This tutorial is used to solve a partitioned heat equation. For information on the non-partitioned case, please refer to [1, p.37ff]. The corresponding FEniCS code can be found on [github:fenics-tutorial](https://github.com/hplgit/fenics-tutorial/blob/master/pub/python/vol1/ft03_heat.py).

In this tutorial the computational domain is partitioned and coupled via preCICE. The coupling roughly follows the approach described in [2].

## Dependencies

For running this tutorial, you have to install

* **preCICE**, see [preCICE wiki](https://github.com/precice/precice/wiki/Building).
* **FEniCS**, see [fenicsproject.org](https://fenicsproject.org/download/).
* **FEniCS adapter**, see [precice/fenics-adapter](https://github.com/precice/fenics-adapter).

## Getting the code for the tutorial

This tutorial is part of the [`precice/tutorials`](https://github.com/precice/tutorials) repository. Please clone the repository. You will find the setup for the structure part of the domain in [`precice/tutorials/HT/partitioned-heat/fenics-fenics`](https://github.com/precice/tutorials/tree/master/HT/partitioned-heat/fenics-fenics).

## Running
For running the case, you have to open two shells in `precice/tutorials/HT/partitioned-heat/fenics-fenics`. There are multiple flags to control the geometry of the domain used and the boundary conditions implemented on the interface of these domains:
* `-i simple` flag in both instances will implement a linear interface which is parallel to the Y-axis
* `-i complex` flag in both instances will implement a circular closed interface bounded in a rectangular domain
* `-d` flag will enforce Dirichlet boundary conditions on the interface and `-n` will enforce Neumann conditions
* Along with `-i simple` you can also optionally specify `-dom left` and `-dom right` to customize which side of the interface computes the Dirichlet boundary condition and which side computes the Neumann conditions. Similarly with `-i complex` you can optionally specify `-dom circular` and `-dom rectangle`.

For running the complex interface case (circular hole bounded in a rectangular domain) you need to use the `-a` flag which uses a RBF interpolation strategy instead of the linear interpolation strategy used for the linear interface.
 
Following commands show how to trigger the default case for the simple linear interface:
Run:
```
python3 heat.py -d -i simple
```
in the first shell to start the solver that computes the Dirichlet problem (by default left part of domain) and run
```
python3 heat.py -n -i simple
```
to start the solver that computes the Neumann problem (by default right part of domain). 

Please note that preCICE configuration file must have the following name: `precice-config.xml` and must be located in the working directory.

## Visualization

Output is written into the folder `out`. You can visualize the content with paraview by opening the `*.pvd` files. The files `HeatDirichlet` and `HeatNeumann` correspond to the numerical solution of the Dirichlet, respectively Neumann, problem, while the files with the prefix `ref` correspond to the analytical reference solution.

![Animation of the partitioned heat equation](images/HT_FEniCS_movie.gif)

## References

[1] Langtangen, Hans Petter, and Anders Logg. "Solving PDEs in Minutes-The FEniCS Tutorial Volume I." (2016). [pdf](https://fenicsproject.org/pub/tutorial/pdf/fenics-tutorial-vol1.pdf)  
[2] Monge, Azahar, and Philipp Birken. "Convergence Analysis of the Dirichlet-Neumann Iteration for Finite Element Discretizations." Proceedings in Applied Mathematics and Mechanics (2016).
