:warning: This page needs updates for preCICE v2 :warning:

Building preCICE on macOS is essentially the same as on [Linux](Building), except some minor difference with dependencies. Here we will consider macOS **High Sierra** (Version 10.13.6).

## Dependencies
You will need to install the required [dependencies](Dependencies). Here we will consider Homebrew but you can use any package manager of your preference.

```
brew update && \
brew install scons eigen libxml2 petsc open-mpi python numpy
```
You may use Mac distributed Python, and numpy from other package manager of your preference (e.g. pip, conda) instead of installing them with Homebrew. 

Homebrew also distributes Boost (currently version 1.67), but we experienced problems for finding the corresponding libraries during building. Instead, build Boost from source as described in [Option 2: Build Boost from source](Dependencies#boost). After the installation, update the dynamic linker's run-time bindings with `sudo update_dyld_shared_cache` (instead of `sudo ldconfig`). Please [contact us](https://github.com/precice/precice/issues) if you manage to build preCICE with Homebrew distributed Boost!

Once the dependencies are installed, update your `~/.bash_profile`. Homebrew installs the packages in `/usr/local/Cellar/`, change this directory accordingly if you are using a different package manager.

```
# preCICE
export PRECICE_ROOT=/Users/Jiho/github/precice

# BOOST
BOOST_ROOT=/usr/local/lib/
export LIBRARY_PATH=$BOOST_ROOT/lib:$LIBRARY_PATH
export LD_LIBRARY_PATH=$BOOST_ROOT/lib:$LD_LIBRARY_PATH
export CPLUS_INCLUDE_PATH=$BOOST_ROOT/include:$CPLUS_INCLUDE_PATH

# Eigen
export CPLUS_INCLUDE_PATH="/usr/local/Cellar/eigen/3.3.5/include/eigen3:$CPLUS_INCLUDE_PATH"

# PETSc
export PETSC_DIR=/usr/local/Cellar/petsc/3.9.3
```

At this point you can start building preCICE just like you would on [Linux](Building#using-scons).

For building with Python option, add the following paths to ~/.bash_profile
```
export PRECICE_PYTHON_LIB="python2.7"
export PRECICE_PYTHON_LIB_PATH="/usr/local/Cellar/python@2/2.7.15_1/bin"
export PRECICE_PYTHON_INC_PATH="/usr/local/Cellar/python@2/2.7.15_1/Frameworks/Python.framework/Headers"
export PRECICE_NUMPY_INC_PATH="/usr/local/Cellar/numpy/1.15.0/lib/python2.7/site-packages/numpy/core/include"
```
If you wish to use Python and numpy from different package manager, change these paths accordingly.

## Targets
When targeting `solib` (shared/dynamic preCICE library), `libprecice.dylib` will be generated. For details of targets please refer to the corresponding wiki for [Targets](Building#targets)

## Linking preCICE

If you are using preCICE as a dynamic library, be sure to add the library location to your dynamic library path.
```
export DYLD_LIBRARY_PATH=$DYLD_LIBRARY_PATH:$PRECICE_ROOT/build/last/
```
For static linking please refer to the corresponding wiki for [linking preCICE](Building#linking-precice)

## XML Configuration
There may be couple of changes required in XML configurations when running preCICE on macOS. The only change required that we experienced so far is `network="lo0"` for TCP/IP sockets (instead of `network="lo"` as you would on Linux).