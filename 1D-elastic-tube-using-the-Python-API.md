In the directory [elastictube1d/PythonTube](https://github.com/precice/elastictube1d/tree/master/PythonTube), you can find the 1D elastic tube example implemented using the Python API of preCICE. **Be aware that this is currently an experimental tool!**

# Setup

* build preCICE like explained [here](https://github.com/precice/precice/wiki/Building).
* build the [Python bindings](https://github.com/precice/precice/blob/develop/src/precice/bindings/python/README.md).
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

* go to ```elastictube1d/PythonTube```.
* run ```python FluidSolver.py precice-config.xml``` and ```python StructureSolver.py precice-config.xml```, each in a different shell.