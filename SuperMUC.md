# Building with CMake

## Build

Building preCICE on SuperMUC or other LRZ systems is very similar to building it locally. The main differences are that we can easily get most of the dependencies through the module system.

### Basic building (without PETSc or Python)

You may build preCICE without PETSc or Python and still use most of its features. See also the [general build instructions](Get-preCICE).

(1) Load some modules (or directly put them in your `.bashrc`)
```
module load gcc/6
module swap mpi.ibm mpi.intel/5.1

module load boost/1.65_gcc
export LIBRARY_PATH=$BOOST_LIBDIR:$LIBRARY_PATH
export CPLUS_INCLUDE_PATH=$BOOST_INCDIR:$CPLUS_INCLUDE_PATH
export BOOST_ROOT=$BOOST_BASE
``` 

(2) Get Eigen: [Download the latest version of Eigen](http://eigen.tuxfamily.org/index.php?title=Main_Page) and copy it to SuperMUC. Specify the path in your `.bashrc`, e.g. 
```
export EIGEN3_ROOT_DIR="$HOME/eigen3"
```

* Don't only get the `eigen/Eigen` folder, copy the complete archive. 
* Don't copy it to your `precice/src`, copy it to a separate direction (e.g. `eigen3`)

(3) Get cmake. The newest version on SuperMUC (3.8) is, unfortunately, too old. We need >= 3.9. [Download the latest stable version](https://cmake.org/download/) and copy it to SuperMUC. Then, e.g. 
```
tar -xzvf cmake-3.13.4.tar.gz
./bootstrap
make -j28
export PATH=$PATH:$HOME/cmake-3.13.4/bin
```

(4) Build preCICE. In the root directory of preCICE:
```
mkdir build/no_petsc_no_python
cd build/no_petsc_no_python
CXX=mpicxx cmake -DPETSC=OFF -DPYTHON=OFF -DCMAKE_BUILD_TYPE=Release ../..
make -j28
```

### PETSc

```
mkdir build/no_python
cd build/no_python
module load petsc/3.8
CXX=mpicxx cmake -DPETSC=ON -DPYTHON=OFF -DCMAKE_BUILD_TYPE=Release ../..
make -j28
```

### Python

So far, we did not get Python to work. Please let us know if you do. 

## Run tests

Use the job system, to run the tests. Get a [standard job script](https://www.lrz.de/services/compute/supermuc/loadleveler/examples_haswell_nodes/) and run:

```
#!/bin/bash
#@ wall_clock_limit = 00:30:00
#@ job_type = MPICH
#@ job_name = Tests
#@ class = test
#@ island_count = 1,1
#@ network.MPI = sn_all,not_shared,us
#@ node = 1
#@ tasks_per_node = 28
#@ output = $(job_name).out
#@ error = $(job_name).err
#@ initialdir = $(home)/precice/build/no_python
#@ energy_policy_tag = my_energy_tag
#@ minimize_time_to_solution = yes
#@ queue
. /etc/profile
. /etc/profile.d/modules.sh

ctest 
```

## Run simulations

When using socket communication on SuperMUC (as well as other LRZ clusters), it is important to specify in the [preCICE configuration file]() that the communication should happen through the Infiniband network (`network="ib0"`), instead of the local network (`network="lo"`). 


# Building with SCons (deprecated)

<details><summary>Please consider building with CMake, or click here to see more details for SCons (...)</summary>
<p>
<!-- We need the above p tag and a line break before we start formatting -->

## Build

Building preCICE on SuperMUC or other LRZ systems is very similar to building it locally. The main differences are that we can easily get most of the dependencies through the module system and that we need to specify `platform=supermuc` in the SCons.

### Basic building (without PETSc or Python)

You may build preCICE without PETSc or Python and still use most of its features. See also the [general build instructions](Building).

* To be put in your .bashrc: 

```
# Needed for building:
module load python/3.5_intel
module load scons/3.0.1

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
... and I added the following in my job script. This is really hacky. If somebody comes up with a better solution let us know! (You cannot add this in your bash, since it conflicts with the module system. Furthermore, non of the modules does this for you) 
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


</p>
</details>