First, clone the [1D elastic tube repository](https://github.com/precice/elastictube1d).

## Dependencies

Additionally you need to take care of the following:

* **preCICE** See the [preCICE repository](https://github.com/precice/precice) for details. Building instructions for preCICE can be found [here](https://github.com/precice/precice/wiki/Building). Make sure that the environment variable `PRECICE_ROOT` points to the preCICE root directory.

* **LAPACK**. You need to install LAPACK. For linux you can simply use ```$ sudo apt-get install liblapack-dev``` to install LAPACK from the official repositories.

## Compilation using CMake

Execute `cmake .` on the command line in the root directory of this tutorial. Afterwards, type `make all`.  After successful compilation you should be able to run the the example as described [here](https://github.com/precice/precice/wiki/Running-the-1D-elastic-tube-example).

In case you CMake cannot find preCICE, make sure to read the page [Linking to preCICE](https://github.com/precice/precice/wiki/Linking-to-preCICE#linking-from-cmake).

## Compilation using SCons (deprecated)

<details><summary>Please consider using CMake (see above). If not, keep reading (...)</summary>
<p>
<!-- We need the above p tag and a line break before we start formatting -->

Execute `scons` on the command line in the root directory of this tutorial. Follow the instructions on the screen to set boolean variables as required. The following boolean variables are of particular interest:

1) *parallel*: set to "on" to compile the parallel version of the tutorial
2) *supermuc*: set to "on" if executing on SuperMUC (www.lrz.de)

In case you link preCICE statically and you use Python (action interface) or PETSc in preCICE, you can control linking of these libraries here similarly to preCICE with the option *python* (default off) and *petsc* (default on).

**Example building command:**
```
$ scons petsc=off python=on
```
</p>
</details>

[Back to the tutorial](https://github.com/precice/precice/wiki/Example-for-FSI:-1D-elastic-tube)