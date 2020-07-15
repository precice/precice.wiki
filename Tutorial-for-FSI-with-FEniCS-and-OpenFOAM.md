## Perpendicular Flap

This tutorial has been developed as a part of Richard Hertrich's bachelor thesis [1].

### Case Setup

The case setup is the same as [this FSI tutorial](https://github.com/precice/precice/wiki/FSI-tutorial).

### Solvers
For the fluid flow OpenFOAM's pimpleFoam (pimpleDyMFoam in older versions) is used. See also our [notes on OpenFOAM](https://github.com/precice/openfoam-adapter/wiki/Notes-on-OpenFOAM).

For the structure we use FEniCS. FEniCS is an open-source computing platform for solving PDEs with FEM. A linear elastic solver is implemented similar to [this one](https://comet-fenics.readthedocs.io/en/latest/demo/elastodynamics/demo_elastodynamics.py.html) 

### Step 1: Required Software

To run the tutorial you need
- preCICE ([get preCICE](https://github.com/precice/precice/wiki/Get-preCICE))
- OpenFOAM
- OpenFOAM Adapter ([building instructions](https://github.com/precice/openfoam-adapter/wiki/Building))
- FEniCS in your active python environment
- [preCICE python bindings](https://github.com/precice/precice/blob/develop/src/precice/bindings/python/README.md) in your active python environment
- [fenics-adapter](https://github.com/precice/fenics-adapter)

### Run
To run the tutorial open two terminals. In one type ```bash ./runFluid```, in the other ```python3 Solid/flap-perp.py``` 

### Visualize
Both OpenFOAM and FEniCS generate files for paraview. Open ```Fluid/Fluid.foam``` and ```Solid/FSI-S/u_fsi.pvd``` in paraview.  Apply a "Warp by Vector" filter on the structure to see the deformation.


## FSI3: Cylinder with a flap

The setup for this tutorial is based on the the cylinder with a flap benchmarking case from Turek and Hron [2].

[[images/FSI_OF_CCX/cylinderFlap.png]]

The flow in the domain is determined by a fixedValue velocity at the inlet (uniform). In the time interval [0-2] seconds, the inlet velocity is linearly increased from 0 to 2 m/s, leading to a Reynolds number of 200, where the diameter of the cylinder is used as the characteristic length scale.

Note that **the inflow condition is not parabolic**, in contrast to what specified at the original benchmarking case [2]. A parabolic inflow is easy to recreate, using for example the third-party package [swak4foam](https://openfoamwiki.net/index.php/Contrib/swak4Foam) that adds the [groovyBC](https://openfoamwiki.net/index.php/Contrib/groovyBC) boundary condition. These packages are **not** required for this tutorial.

Note that **the structure solver uses a linear elastic model** in contrast to [2], where a hyperelastic model is used.

### Running and Visualization

Run the tutorial in two terminals: ```bash ./runFluid``` in one and ```python3 Solid/cyl-flap.py``` in the other. The simualation takes much longer to compute than the perpendicular flap in a channel.

Open ```Fluid/Fluid.foam``` and ```Solid/FSI-S/u_fsi.pvd```in paraview to visualize the results. A ```Warp-by-vector``` filter reveals the deformation of the flap.

[[images/FEniCS_OF_FSI3_disp.png]]

## Disclaimer

This offering is not approved or endorsed by OpenCFD Limited, producer and distributor of the OpenFOAM software via www.openfoam.com, and owner of the OPENFOAM® and OpenCFD® trade marks.


## References

[1]  R. Hertrich. Partitioned Fluid Structure Interaction: Coupling FEniCS and OpenFOAM via preCICE. Technical University of Munich. 2019.
[2]  S. Turek, J. Hron, M. Madlik, M. Razzaq, H. Wobker, and J. Acker. Numerical simulation and benchmarking of a monolithic multigrid solver for fluid-structure interaction problems with application to hemodynamics. In H.-J. Bungartz, M. Mehl, and M. Schäfer, editors, Fluid Structure Interaction II: Modelling, Simulation, Optimization, page 432. Springer Berlin Heidelberg, 2010.



