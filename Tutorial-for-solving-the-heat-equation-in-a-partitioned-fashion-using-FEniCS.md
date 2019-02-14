## Background

This tutorial is used to solve a partitioned heat equation. For information on the non-partitioned case, please refer to [1, p.37ff]. The corresponding FEniCS code can be found on [github:fenics-tutorial](https://github.com/hplgit/fenics-tutorial/blob/master/pub/python/vol1/ft03_heat.py).

In this tutorial the computational domain is partitioned and coupled via preCICE. The coupling roughly follows the approach described in [2].

## Dependencies

For running this tutorial, you have to install

* **preCICE**, see [preCICE wiki](https://github.com/precice/precice/wiki/Building).
* **FEniCS**, see [fenicsproject.org](https://fenicsproject.org/download/).
* **FEniCS adapter**, see [precice/fenics-adapter](https://github.com/precice/fenics-adapter).

## Getting the code for the tutorial

This tutorial is part of the [`precice/tutorials`](https://github.com/precice/tutorials) repository. Please clone the repository. You will find the setup for the structure part of the domain in [`precice/tutorials/HT/partitioned-heat/fenics-fenics`](https://github.com/precice/tutorials/tree/master/CHT/flow-over-plate/buoyantPimpleFoam-fenics).

## Running

For running the cas, you have to open two shells in `precice/tutorials/HT/partitioned-heat/fenics-fenics` and run the following commands:

Run 
```
python3 heat.py -d
```
in the first shell to start the solver that computes the Dirichlet problem (left part of domain) and run
```
python3 heat.py -n
```
to start the solver that computes the Neumann problem (right part of domain). 

Please note that preCICE configuration file must have the following name: `precice-config.xml` and must be located in the working directory.

## Visualization

Output is written into the folder `out`. You can visualize the content with paraview by opening the `*.pvd` files. The files `HeatDirichlet` and `HeatNeumann` correspond to the numerical solution of the Dirichlet, respectively Neumann, problem, while the files with the prefix `ref` correspond to the analytical reference solution.

![Animation of the partitioned heat equation](images/HT_FEniCS_movie.gif)

## References

[1] Langtangen, Hans Petter, and Anders Logg. "Solving PDEs in Minutes-The FEniCS Tutorial Volume I." (2016). [pdf](https://fenicsproject.org/pub/tutorial/pdf/fenics-tutorial-vol1.pdf)  
[2] Monge, Azahar, and Philipp Birken. "Convergence Analysis of the Dirichlet-Neumann Iteration for Finite Element Discretizations." Proceedings in Applied Mathematics and Mechanics (2016).
