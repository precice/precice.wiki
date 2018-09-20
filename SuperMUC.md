## Build

Building preCICE on SuperMUC or other LRZ systems is very similar to building it locally. The main differences are that we can easily get most of the dependencies through the module system and that we need to specify `platform=supermuc` in the SCons.

### Basic building (without PETSc or Python)

You may build preCICE without PETSc or Python and still use most of its features. See also the [general build instructions](Building).

* To be put in your .bashrc: 

```
# Needed for building:

module load python/2.7_intel # For precice's scons
module load scons # For precice

# Compiler
module swap gcc gcc/6

# Boost
module load boost/1.65_gcc
export LIBRARY_PATH=$BOOST_LIBDIR:$LIBRARY_PATH
export CPLUS_INCLUDE_PATH=$BOOST_INCDIR:$CPLUS_INCLUDE_PATH
export BOOST_ROOT=$BOOST_BASE # for CMake

# MPI
# You may want to change the default IBM MPI to the Intel MPI. However, preCICE works with both.
module swap mpi.ibm mpi.intel

```
* get any other dependencies needed, which are not available through modules (e.g. Eigen).
* `mkdir software; cd software; mkdir src; cd src`
* copy precice here (you cannot reach gitlab from supermuc)
* `cd precice`
* `scons python=off petsc=off compiler=mpicxx build=Release platform=supermuc` (note: `build=release` for preCICE older than v1.1.0)

When running a test case with a large number of cores on the $WORK disk you should use the scons option ```platform=supermuc``` in order to create `.address` files in separate folders instead of files.

### PETSc

* Use the [PETSc version provided from the LRZ](https://www.lrz.de/services/software/parallel/petsc/): `module load petsc/3.8`
* Compile as usual with petsc=on.

### Python
 * To be put in your .bashrc: 
```
export PRECICE_PYTHON_LIB_PATH=/lrz/sys/tools/python/2.7_anaconda_nompi/lib64
export PRECICE_PYTHON_INC_PATH=/lrz/sys/tools/python/2.7_anaconda_nompi/include/python2.7
export PRECICE_NUMPY_INC_PATH=/lrz/sys/tools/python/2.7_anaconda_nompi/lib64/python2.7/site-packages/numpy/core/include
```
* ... and I added the following in my job script. This is really hacky. If somebody comes up with a better solution let us know! (You cannot add this in your bash, since it conflicts with the module system. Furthermore, non of the modules does this for you) 
```
export LD_LIBRARY_PATH=/lrz/sys/tools/python/2.7_anaconda_nompi/lib64:$LD_LIBRARY_PATH
```

## Run the tests

The `compileAndTest.py` script requires Python 3. Since the default python module is `python/2.7_anaconda_nompi`, we will also load the `python/3.3_anaconda_nompi`. However, we need to unload the old one first.

Additionally, keep in mind that the environment that the Anaconda modules load conflicts with gcc. Therefore, do the following, only for the tests:

```
module unload python
module unload gcc
module load python/3.3_anaconda_nompi
module load gcc/5
```

The tests run in parallel, using 4 MPI processes. Therefore, we need to run the tests on a compute node.

In the `tools/` directory, you may find a [sample job script for testing preCICE](https://github.com/precice/precice/blob/develop/tools/JobCommandFiles/testJob.supermuc).

## Run simulations

When using socket communication on SuperMUC (as well as other LRZ clusters), it is important to specify in the [preCICE configuration file]() that the communication should happen through the Infiniband network (`network="ib0"`), instead of the local network (`network="lo"`). 