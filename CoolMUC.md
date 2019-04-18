# Building with CMake

## Build

Building preCIC on CoolMUC is similar building it on other supercomputers. If you load modules for any preCICE related installation, make sure the used mpi versions are consistent. This is also relevant for any solver you want to couple with preCICE. Therefore, it might be helpful to have a look in your solvers module installation before you start compiling preCICE. You can use `module show` to get information about specific modules.

### Basic building (without PETSc or Python)

Most of the necessary dependencies for a basic building are available via modules. We make here exemplary usage of `mpi.intel/2018_gcc` for the mpi dependency:
```
module load gcc/7
module load mpi.intel/2018_gcc
module load boost/1.68.0
module load cmake/3.12.1
```
Steps for the Eigen dependency are describes in the [SuperMUC wiki](https://github.com/precice/precice/wiki/SuperMUC). Afterwards, follow the usual building instructions for CMake. 

If you want to install a solver/adapter, which has **yaml** as dependency (e.g. OpenFOAM-adapter or CalculiX-adapter), its compilation will probably lead to linking errors. 