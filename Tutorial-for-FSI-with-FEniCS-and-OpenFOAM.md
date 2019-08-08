# Perpendicular Flap

## Case Setup

The case setup of is the same as [this FSI tutorial](https://github.com/precice/precice/wiki/FSI-tutorial). 


## Solvers
For the fluid flow OpenFOAM's pimpleFoam (pimpleDyMFoam in older versions) is used. See also our [notes on OpenFOAM](https://github.com/precice/openfoam-adapter/wiki/Notes-on-OpenFOAM).

For the structure we use FEniCS. FEniCS is an open-source computing platform for solving PDEs with FEM. A linear elastic solver is implemented similar to [this one](https://comet-fenics.readthedocs.io/en/latest/demo/elastodynamics/demo_elastodynamics.py.html) 

## Step 1: Required Software

To run the tutorial you need
- preCICE ([get preCICE](https://github.com/precice/precice/wiki/Get-preCICE))
- OpenFOAM
- OpenFOAM Adapter ([building instructions](https://github.com/precice/openfoam-adapter/wiki/Building))
- FEniCS in your active python environment
- [preCICE python bindings](https://github.com/precice/precice/blob/develop/src/precice/bindings/python/README.md) in your active python environment
- fenics-adapter for FSI (currently on [this branch](https://github.com/richahert/fenics-adapter/tree/fsi-pr))

## Run
To run the tutorial open two terminals. In one type ```bash ./runFluid```, in the other ```python3 Solid/flap-perp.py``` 

## Visualize
Both OpenFOAM and FEniCS generate files for paraview. Open ```Fluid/Fluid.foam``` and ```Solid/FSI-S/u_fsi.pvd``` in paraview.  Apply a "Warp by Vector" filter on the structure to see the deformation.

## Results

# FSI3 with linear-elastic Flap
The FSI3 Case is described in the [


## Disclaimer

This offering is not approved or endorsed by OpenCFD Limited, producer and distributor of the OpenFOAM software via www.openfoam.com, and owner of the OPENFOAM® and OpenCFD® trade marks.




