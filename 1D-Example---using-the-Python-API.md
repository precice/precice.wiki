In the [PythonTube](https://github.com/precice/elastictube1d/tree/master/PythonTube) directory, you can find the `elastictube1D` example implemented using the python API of preCICE. **Be aware that this is currently an experimental tool!**

# Setup

* build preCICE like explained [here](https://github.com/precice/precice/wiki/Building).
* build the [python bindings](https://github.com/precice/precice/blob/develop/src/precice/bindings/python/README.md).
* clone the [elastictube1d repository](https://github.com/precice/elastictube1d).

# Additional Python Dependencies

For running the `elastictube1d` example, you need the following python modules:

* numpy
* scipy
* matplotlib
* vtk

# Running

* go to ```elastictube1d/PythonTube```.
* run ```python FluidSolver.py precice-config.xml``` and ```python StructureSolver.py precice-config.xml```, each in a different shell.

# Setup and Running using Anaconda [experimental]

You can use anaconda to get this example running. Helper scripts are provided in the folder ```building```.

* install [Anaconda](https://www.anaconda.com/download/#linux).
* define the following in `precice_config.sh`:
  ```
  ANACONDA_ROOT=<path/to/anaconda/installation>
  PRECICE_ROOT=<path/to/precice/folder>
  ELASTICTUBE_ROOT=<path/to/elastictube1d/folder>
  ``` 

* run ```./elastictube_install.sh```. This file initializes your anaconda environment ```precice_tube``` and creates the python adapter.
* use ```elastictube_activate.sh``` to activate the environment ```precice_tube``` via ```source elastictube_activate.sh```.
* go to ```$ELASTICTUBE_ROOT/PythonTube```.
* run ```python FluidSolver.py precice-config.xml``` and ```python StructureSolver.py precice-config.xml```, each in a different shell. Don't forget to activate the environment ```precice_tube```.