First, clone the [1D elastic tube repository](https://github.com/precice/elastictube1d).

## Dependencies

Additionally you need to take care of the following:

* **preCICE** See the [preCICE repository](https://github.com/precice/precice) for details. Building instructions for preCICE can be found [here](https://github.com/precice/precice/wiki/Building).

* **LAPACK**. You need to install LAPACK. For linux you can simply use ```$ sudo apt-get install liblapack-dev``` to install LAPACK from the official repositories.

## Compilation using CMake

Execute `cmake .` on the command line in the root directory of this tutorial. Afterwards, type `make all`.  After successful compilation you should be able to run the the example as described [here](https://github.com/precice/precice/wiki/Running-the-1D-elastic-tube-example).

In case you CMake cannot find preCICE, make sure to read the page [Linking to preCICE](https://github.com/precice/precice/wiki/Linking-to-preCICE#linking-from-cmake).

[Back to the tutorial](https://github.com/precice/precice/wiki/Example-for-FSI:-1D-elastic-tube)