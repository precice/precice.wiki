# Building with CMake

## Build

Building preCICE on SuperMUC or other LRZ systems is very similar to building it locally. The main differences are that we can easily get most of the dependencies through the module system.

### Basic building (without Python)

You may build preCICE without PETSc or Python and still use most of its features. See also the [general build instructions](Get-preCICE).

(1) Load some modules (or directly put them in your `.bashrc`)
```
module load gcc/6
module swap mpi.ibm mpi.intel/5.1
module load petsc/3.8
module load boost/1.65_gcc
export BOOST_ROOT=$BOOST_BASE
``` 

(2) Get Eigen: [Download the latest version of Eigen](http://eigen.tuxfamily.org/index.php?title=Main_Page) and copy it to SuperMUC. Specify the path in your `.bashrc`, e.g. 
```
export EIGEN3_ROOT="$HOME/eigen3"
```

* Don't only get the `eigen/Eigen` folder, copy the complete archive. 
* Don't copy it to your `precice/src`, copy it to a separate directory (e.g. `eigen3`)

(3) Get cmake. The newest version on SuperMUC (3.8) is, unfortunately, too old. We need >= 3.10.2. [Download the latest stable version](https://cmake.org/download/) and copy it to SuperMUC. Then, e.g. 
```
tar -xzvf cmake-3.13.4.tar.gz
./bootstrap
make -j28
export PATH=$PATH:$HOME/cmake-3.13.4/bin
```

(4) Build preCICE. In the root directory of preCICE:
```
mkdir build/no_python
cd build/no_python
CXX=mpicxx cmake -DPYTHON=OFF -DCMAKE_BUILD_TYPE=Release ../..
make -j28
```

### Without PETSc

```
mkdir build/no_petsc_no_python
cd build/no_petsc_no_python
CXX=mpicxx cmake -DPETSC=OFF -DPYTHON=OFF -DCMAKE_BUILD_TYPE=Release ../..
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
</p>
</details>

### Installing the Python Bindings for Python 2.7.17

<details><summary>Guide to installing the Python bindings for 2.7.17 (...)</summary>
<p>
<!-- We need the above p tag and a line break before we start formatting -->

This guide provides steps to install python bindings for precice-1.6.1 for a packaged conda environment Python 2.7.17 on the SuperMUC. Note that preCICE no longer supports Python 2 after v1.4.0. Hence, some modifications to the python setup code was necessary. Most steps are similar if not identical to the basic guide without petsc or python above. This guide assumes that the Eigen dependencies have already been installed.

Load the prerequisite libraries:
```
module load gcc/7
module unload mpi.intel
module load mpi.intel/2018_gcc
module load cmake/3.12.1
```
At the time of this writing `module load boost/1.68.0` is no longer available. Instead
boost 1.65.1 was installed per the `boost and yaml-cpp` guide above. 

A packaged conda environment was used as there were several dependencies required. The required
dependencies for preCICE are:
- numpy
- mpi4py

Note that mpi4py may result in conda pack falsely detecting clobbering. If this is the case, separately
install mpi4py on SuperMUC.

We pass the right directories so that the CMAKE modules can find Python and Numpy. Note
that you can swap out `libpython2.7.so` to the required python version depending on your default
python version.
The rest of the installation continues as expected
```
mkdir build && cd build
cmake -DBUILD_SHARED_LIBS=ON -DPETSC=OFF -DPYTHON=ON -DCMAKE_INSTALL_PREFIX=/path/to/precice -DCMAKE_BUILD_TYPE=RelWithDebInfo .. -DPYTHON_INCLUDE_DIR=$(python -c "from distutils.sysconfig import get_python_inc; print(get_python_inc())")  -DPYTHON_LIBRARY=$(python -c "import distutils.sysconfig as sysconfig; print(sysconfig.get_config_var('LIBDIR')+'/libpython2.7.so')") -DNumPy_INCLUDE_DIR=$(python -c "import numpy; print(numpy.get_include())")
make -j 12
make install
```

After installing, make sure you add the preCICE installation paths to your `.bashrc`, so that other programs can find it:
```
export PRECICE_ROOT="path/to/precice_install"
export PKG_CONFIG_PATH="path/to/precice_install/lib/pkgconfig:${PKG_CONFIG_PATH}"
export CPLUS_INCLUDE_PATH="path/to/precice_install/include:${CPLUS_INCLUDE_PATH}"
export LD_LIBRARY_PATH="path/to/precice_install/lib:${LD_LIBRARY_PATH}"
```
Then, navigate to the python_future bindings script.
```
cd /path/to/precice/src/precice/bindings/python_future
```
Append the following to the head of the file to allow Python2 to run Python3 code. Note that
importing `unicode_literals` from `future` will cause errors in `setuptools` methods as string literals 
in code are interpreted as `unicode` with this import.
```
from __future__ import (absolute_import, division,
                        print_function)
from builtins import (
         bytes, dict, int, list, object, range, str,
         ascii, chr, hex, input, next, oct, open,
         pow, round, super,
         filter, map, zip)
```
Modify `mpicompiler_default = "mpic++"` to `mpicompiler_default = "mpicxx"` in line 100.
Run the setup file using the default Python 2.7.17.
```
python setup.py install --user
```
</p>
</details>


