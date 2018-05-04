In the [PythonTube](https://github.com/precice/elastictube1d/tree/master/PythonTube) directory, you can find the elastictube1D example implemented using the python API of preCICE. **Be aware that this is currently an experimental tool!**

# Setup and Running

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