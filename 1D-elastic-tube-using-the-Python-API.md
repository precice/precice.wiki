In the directory [elastictube1d/python](https://github.com/precice/elastictube1d/tree/master/python) of the [elastictube1d repository](https://github.com/precice/elastictube1d), you can find the 1D elastic tube example implemented using the Python API of preCICE. **Be aware that this is currently an experimental tool!**

# Setup

* build preCICE like explained [here](https://github.com/precice/precice/wiki/Building).
* build the [Python bindings](https://github.com/precice/python-bindings).
* clone the [1D elastic tube repository](https://github.com/precice/elastictube1d).

# Additional Python Dependencies

For running the 1D elastic tube example, you need the following Python modules:

* numpy
* scipy
* matplotlib
* vtk
* tkinter
* mpi4py

# Running

* go to ```elastictube1d/python```.
* run ```python3 FluidSolver.py precice-config.xml``` and ```python3 StructureSolver.py precice-config.xml```, each in a different shell.