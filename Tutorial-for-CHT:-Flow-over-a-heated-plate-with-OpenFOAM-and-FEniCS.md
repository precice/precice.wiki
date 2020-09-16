## Case Setup: flow over heated plate

The setup for this tutorial is identical to the [flow over heated plate using OpenFOAM](https://github.com/precice/openfoam-adapter/wiki/Tutorial-for-CHT:-Flow-over-a-heated-plate#case-setup).

## Dependencies

For running this tutorial, you have to install

* **preCICE**, see [preCICE wiki](https://github.com/precice/precice/wiki/Building).
* **OpenFOAM**, see [Notes on OpenFOAM](https://github.com/precice/openfoam-adapter/wiki/Notes-on-OpenFOAM).
* **OpenFOAM adapter**, see [OpenFOAM adapter wiki](https://github.com/precice/openfoam-adapter/wiki/Building). If you have problems compiling, see the [troubleshooting section](#troubleshooting) below.
* **FEniCS**, see [fenicsproject.org](https://fenicsproject.org/download/).
* **FEniCS adapter**, see [precice/fenics-adapter](https://github.com/precice/fenics-adapter).

### Testing your installation

* **OpenFOAM and OpenFOAM adapter:** To make sure that everything is working properly, you should run the following tutorial case: https://github.com/precice/openfoam-adapter/wiki/Tutorial-for-CHT:-Flow-over-a-heated-plate.
* **FEniCS:** To make sure that fenics is working properly, you should run at least one of the tutorials on https://github.com/hplgit/fenics-tutorial/tree/master/pub/python/vol1.

### Troubleshooting

* you can check your fenics version by typing `dolfin-version`
* for newer fenics versions, you might have to replace `u_e.vector().array()` with `u_e.vector().get_local()`. (newer: 2017.2.0, older:1.6)
* if you get strange errors with Dolfin, make sure that you have sympy version 1.1.1 (see [here](https://www.allanswered.com/post/gnewm/vectorfunctionspace-not-working-in-2018-1-since-there-are-no-variables-in-the-expression-0-0-it-cannot-be-differentiated/)). You can check your sympy version via `python3 -c "import sympy; print(sympy.__version__)"`. If you have to downgrade sympy, remove it first via `sudo apt-get remove --auto-remove python3-sympy`. Then install it using pip `sudo pip install sympy==1.1.1`. Probably, you will have to reinstall fenics after autoremoving sympy.

## Get the FEniCS Structure case

The OpenFOAM-FEniCS tutorial is part of the [`precice/tutorials`](https://github.com/precice/tutorials) repository. Please clone the repository. You will find the setup for the structure part of the domain in [`precice/tutorials/CHT/flow-over-plate/buoyantPimpleFoam-fenics`](https://github.com/precice/tutorials/tree/master/CHT/flow-over-plate/buoyantPimpleFoam-fenics). However, the setup for the fluid part is still missing.

## Get the OpenFOAM Fluid case

As a next step, you have to copy the Folder `Fluid` and all its contents from [`precice/openfoam-adapter/tutorials/CHT/flow-over-plate/buoyantPimpleFoam-laplacianFoam`](https://github.com/precice/openfoam-adapter/tree/master/tutorials/CHT/flow-over-plate/buoyantPimpleFoam-laplacianFoam) into [`precice/tutorials/CHT/flow-over-plate/buoyantPimpleFoam-fenics`](https://github.com/precice/tutorials/tree/master/CHT/flow-over-plate/buoyantPimpleFoam-fenics). Side remark: This is just the Fluid case you already used in the previous tutorial for flow over a heated plate with OpenFOAM (see [here](https://github.com/precice/openfoam-adapter/wiki/OpenFOAM-setup-(fluid))).

## Running

To start the fluid solver (OpenFOAM), run the following commands in a shell opened in `precice/tutorials/CHT/flow-over-plate/buoyantPimpleFoam-fenics`:

```
blockMesh -case Fluid
buoyantPimpleFoam -case Fluid
```

To start the solid solver (FEniCS), run the following command in a shell opened in the same folder:

```
python3 Solid/heat.py
```

### Visualization

To create VTK output for the Fluid solver, go to the directory `precice/tutorials/CHT/flow-over-plate/buoyantPimpleFoam-fenics/Fluid` and run `foamToVTK`. Now you can use paraview to visualize the output. The solid solver's output is stored in `precice/tutorials//CHT/flow-over-plate/buoyantPimpleFoam-fenics/Solid/VTK` (open `Solid.pvd`), the Fluid solver's output is stored in `precice/tutorials//CHT/flow-over-plate/buoyantPimpleFoam-fenics/Fluid/VTK` (open `Fluid_..vtk`). The fluid dataset is a 3D dataset, therefore you should extract a **Slice** first (Z normal, origin at (x,y,z) = (x,y,0.0001)). Then you can combine this slice and the solid 2D dataset into a single dataset using **Group Datasets**.

![Visualization of the temperature](images/CHT_OpenFOAM_FEniCS.png)

We observe that the contour lines visualizing the temperature are continuous across the coupling interface. This validates that the coupling conditions are implemented correctly.

This is how your setup in paraview should look like, to obtain this output:

![Paraview](images/CHT_OpenFOAM_FEniCS_paraview.png)

## Disclaimer

This offering is not approved or endorsed by OpenCFD Limited, producer and distributor of the OpenFOAM software via www.openfoam.com, and owner of the OPENFOAM® and OpenCFD® trade marks.