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

If you want to install a solver/adapter, which has **yaml-cpp** as dependency (e.g. OpenFOAM-adapter or CalculiX-adapter), its compilation will probably lead to linking errors for yaml-cpp versions yaml-cpp >= 0.6. Since a yaml-cpp < 0.6 requires boost < 1.67 and preCICE needs at least a boost version >= 1.65.1, we need to compile our own boost. Therefore, download the desired (in your case 1.65.1) boost version from the [boost version history](https://www.boost.org/users/history/) and copy it to CoolMUC.
```
tar -xzvf boost_1_65_1.tar.gz
cd boost_1_65_1
./bootstrap.sh --with-libraries=log,thread,system,filesystem,program_options,test --prefix=/path/to/installation/target
./b2 install
```
This installs boost in your prefix directory. You need to add the `prefix/lib` path to your `LD_LIBRARY_PATH` and your `prefix/include` path to your `CPLUS_INCLUDE_PATH`. Additionally, set the `BOOST_ROOT` according to your 
prefix. If your prefix is `$SCRATCH/local`, the result might look like:
```
export LD_LIBRARY_PATH="$SCRATCH/local/lib:${LD_LIBRARY_PATH}"
export CPLUS_INCLUDE_PATH="$SCRATCH/local/include:${CPLUS_INCLUDE_PATH}"
export BOOST_ROOT='/gpfs/scratch/pr63so/ge29liv3/local'`
```
Then, follow the description above (without loading the boost module).

If you have finished your installation, make sure you add your preCICE installation path to your `PKG_CONFIG_PATH`, so that other programs find it:
```
export PKG_CONFIG_PATH="/my/precice/install/prefix/lib/pkgconfig"
```