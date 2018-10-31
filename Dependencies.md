This page describes the dependencies used by preCICE and how to build them. After you install them, you may proceed with [building preCICE](https://github.com/precice/precice/wiki/Building).

## Table of contents
* [The easy way](Dependencies#the-easy-way)
* [C++ compiler](Dependencies#c-compiler) (with support for C++11, GCC version >= 5)
* [SCons](Dependencies#scons)
* [CMake](Dependencies#cmake) (version high enough to support your boost version)
* [Eigen](Dependencies#eigen)
* [Boost](Dependencies#boost) (version >= 1.60)
* [libxml2](Dependencies#libxml2)
* [PETSc (optional)](Dependencies#petsc-optional) (version >= 3.6)
* [Python (optional)](Dependencies#python-optional) (with NumPy)
* [MPI (optional)](Dependencies#mpi-optional) (warning: problems with MPI_Ports using OpenMPI >= 2)

## The easy way
If you want build preCICE on your own computer and you are using one of the following Linux distributions, we provide a summary here to quickly install everything you need. If everything works, you may ignore the rest of this page.

### Ubuntu 18.04

In Ubuntu 18.04 (or any other version, starting from 16.10), everything is available through the distribution's repositories:

```
sudo apt update && \
sudo apt install build-essential scons libeigen3-dev libxml2-dev petsc-dev libboost-all-dev python-dev python-numpy
```

You also need to add the following in your `~/.bashrc` file (modify the paths, if needed):

```
# Eigen
export CPLUS_INCLUDE_PATH="/usr/include/eigen3:$CPLUS_INCLUDE_PATH"

# PETSc
export PETSC_DIR=/usr/lib/petscdir/3.7/
export LD_LIBRARY_PATH=$PETSC_DIR/lib:$LD_LIBRARY_PATH
export CPATH=$PETSC_DIR/include:$CPATH
export LIBRARY_PATH=$PETSC_DIR/lib:$LIBARY_PATH
export PYTHONPATH=$PETSC_DIR/lib:$PYTHONPATH
```

**Note:** We are currently investigating a [problem with the PETSc parallel RBF mapping](https://github.com/precice/precice/issues/115) in Ubuntu 17.10/18.04. If you want to ignore the respective tests, read the [Tests Troubleshooting](https://github.com/precice/precice/wiki/Tests#troubleshooting). There is also a problem with MPI_Ports when using OpenMPI 2 or newer. These issues are under investigation.

**Note:** If you are using the development version of preCICE and you install boost using `apt-get` on Ubuntu 18.04, you might not be able to compile preCICE successfully. A quick fix is to build boost 1.67 from source (see below). The related issue can be found [here](https://github.com/precice/precice/issues/176).

### Ubuntu 16.04

In Ubuntu 16.04, almost everything is available through the distribution's repositories. You only have to install Boost in another way, since only an older, incompatible version is available.

1. Install all the available dependencies through APT:
   ```
   sudo apt update && \
   sudo apt install build-essential scons libeigen3-dev libxml2-dev petsc-dev python-dev python-numpy
   ```
2. Install Boost. In the Ubuntu 16.04 repositories, only Boost 1.58 is avaiable, in which the VMD library is missing. This can be added manually, if you want to save the time of building Boost from source. However, because of changes in the Boost testing library, building and running tests is not supported if you install Boost in this way.

   The easy and quick way (which does not support tests) is to install Boost using [option 3](Dependencies#boost). The longer but suggested way is to build Boost from source ([option 2](Dependencies#boost)).

3. Add the following in your `~/.bashrc` (e.g. with `gedit ~/.bashrc`):
   ```
   # Eigen
   export CPLUS_INCLUDE_PATH="/usr/include/eigen3:$CPLUS_INCLUDE_PATH"
   
   # PETSc
   export PETSC_DIR=/usr/lib/petscdir/3.6.2/
   export PETSC_ARCH=x86_64-linux-gnu-real
   export LD_LIBRARY_PATH=$PETSC_DIR/$PETSC_ARCH/lib:$LD_LIBRARY_PATH
   export CPATH=$PETSC_DIR/include:$PETSC_DIR/$PETSC_ARCH/include:$CPATH
   export LIBRARY_PATH=$PETSC_DIR/$PETSC_ARCH/lib:$LIBARY_PATH
   export PYTHONPATH=$PETSC_DIR/$PETSC_ARCH/lib:$PYTHONPATH
   ```
4. When running SCons to build preCICE, don't build the `tests` [target](Building#targets). For example, run it like this (specified targets, but only `solib` and `symlink`):
   ```
   scons petsc=yes python=no -j 4 solib symlink
   ```

### Ubuntu 14.04

Ubuntu 14.04 has very old versions of the required dependencies. Therefore, you will need to build most of them (even the compiler) from source. As 14.04 is approaching its end-of-life in 2019, please consider upgrading, if possible.

## C++ compiler
A C++ compiler with C++11 features is needed to build preCICE.

If you are using the [GNU Compiler Collection](https://gcc.gnu.org/), at least version 5 is required.

If you are using Debian/Ubuntu, the `build-essential` package will install everything needed.

When compiling with `MPI=on`, you need to use a compatible MPI compiler/wrapper. For example, check if the `mpicxx --version` reports a compatible GCC version.

## SCons
preCICE is built using [SCons](http://scons.org/) and the latest version should work.

It is usually available through your package manager (e.g. `scons` in Debian/Ubuntu).

## Eigen
preCICE uses [Eigen](http://eigen.tuxfamily.org/) for linear algebra computations and the latest version should work.

### Option 1: Download the Eigen headers

Eigen is a header-only library, i.e. it's being compiled into preCICE. You can download the source and extract the `Eigen/` subfolder into the preCICE `src/` directory.

### Option 2: Install Eigen through your package manager

You may as well install Eigen through your package manager (e.g. package `libeigen3-dev`).

If Eigen is installed but SCons cannot find it, you may need to set the `CPLUS_INCLUDE_PATH` environment variable for compilation, like this:

```
CPLUS_INCLUDE_PATH="/usr/include/eigen3" scons [...]
```

## CMake

If you want to build preCICE using cmake, you can also do this. However, your cmake version might be to old for your boost version (see [here](https://stackoverflow.com/a/42124857/5158031) for more information). You can check your cmake version using `cmake --version`

### Option 1: Install cmake from your package manager

If you use Ubuntu, you get cmake through your distribution:
```
sudo apt update && \
sudo apt install cmake
```
**Warning:** the cmake version provided by your package manager might be too old (see above). Then you have to continue with option 2.

### Option 2: Install cmake from source

See [this page](https://askubuntu.com/questions/355565/how-do-i-install-the-latest-version-of-cmake-from-the-command-line/865294#865294) for instructions.

## Boost
preCICE uses [Boost](http://www.boost.org/) for several features and at least version 1.60.0 or higher is required. While Boost 1.67 or newer also works with preCICE, it may complicate how you install adapters that use yaml-cpp.

You might save some time and space by installing only the necessary libraries:
* `boost_log`
* `boost_log_setup`
* `boost_thread` 
* `boost_system` 
* `boost_filesystem` 
* `boost_program_options` 
* `boost_unit_test_framework`

These libraries may also depend on other Boost libraries. Make sure that these get installed, too.

The following header-only Boost libraries are also needed: `vmd`, `geometry`, `signals2`.

### Option 1: Install Boost from your package manager
If you use Ubuntu, at least version 16.10, you get a suitable version through your distribution:
```
sudo apt update && \
sudo apt install libboost-dev libboost-log-dev libboost-thread-dev libboost-system-dev libboost-filesystem-dev libboost-program-options-dev libboost-test-dev
```

If, for any reason, the dependencies of Boost on itself are not resolved correctly, try installing the complete colection: `libboost-all-dev`.

### Option 2: Build Boost from source
If your distribution provides an older version of Boost, you need to build it from source. Here is an example for Ubuntu 16.04 and Boost 1.66:
1. [Download](http://www.boost.org/users/download/) and extract Boost into any directory. Switch to that directory.
2. Prepare the installation, selecting only the libraries that need to be built (this does not affect the header-only libraries). We will later move these files to the system directory `/usr/local`. Execute: 
   ```
   ./bootstrap.sh --with-libraries=log,thread,system,filesystem,program_options,test --prefix=/usr/local
   ```
3. Install the libraries. Since `/usr/local` is a system directory, we need root access: 
   ```
   sudo ./b2 install
   ```
   This will copy the libraries to `/usr/local/lib` and the all the Boost headers to `/usr/local/include`. You may then remove the Boost directory.
4. Update the dynamic linker's run-time bindings:
   ```
   sudo ldconfig
   ```

For more information, please refer to the "[Getting Started](http://www.boost.org/doc/libs/1_66_0/more/getting_started/unix-variants.html#easy-build-and-install)" instructions of Boost.

*If you do not have root access*, choose another prefix and set the appropriate environment variables:
```
# ==== boost ====
BOOST_ROOT=$HOME/software/boost # replace with the actual path
export LIBRARY_PATH=$BOOST_ROOT/lib:$LIBRARY_PATH
export LD_LIBRARY_PATH=$BOOST_ROOT/lib:$LD_LIBRARY_PATH
export CPLUS_INCLUDE_PATH=$BOOST_ROOT/include:$CPLUS_INCLUDE_PATH
```

Note: You may already have an older version, e.g. as part of a solver installation (e.g. OpenFOAM). Be cautious, as auto-removing the old version may uninstall your solver.

### Option 3: Install an older Boost version and add any missing files manually

If you want to avoid building Boost from source, you may still try to install Boost from your package manager and add any missing libraries manually, from a newer version, provided that they are compatible. *Keep in mind that this is a **workaround, only known to work with 16.04**!* For example, it is not so easy to bypass this problem like this in Ubuntu 14.04.

For example, Ubuntu 16.04 comes with Boost 1.58. The only feature that preCICE requires from the newer versions is the [VMD](http://www.boost.org/doc/libs/1_66_0/libs/vmd/doc/html/index.html) Boost library.

1. Install the available Boost libraries and header files, as described in Option 1.
2. Download and extract the [Boost VMD, version 1.60](https://github.com/boostorg/vmd/releases/tag/boost-1.60.0), since it is the closest to 1.58:
   ```
   wget https://github.com/boostorg/vmd/archive/boost-1.60.0.tar.gz
   tar -xzvf boost-1.60.0.tar.gz
   cd vmd-boost-1.60.0/
   ```
3. Copy the headers directory `include/boost/vmd` into the system directory `/usr/local/include/boost/`:
   ```
   sudo cp -r include/boost/vmd/ /usr/local/include/boost/vmd/
   ```
   You may delete the `boost-1.60.0.tar.gz` and `vmd-boost-1.60.0/` afterwards.
4. When running SCons to build preCICE, don't build the `tests` target (to be able to run the tests), since it is incompatible with Boost 1.58. Read more in [Targets](Building#targets).

## libxml2
preCICE uses [libxml2](http://www.xmlsoft.org/) for parsing the configuration file and the latest version should work.

Most likely, the library is already installed. In order to compile preCICE, you also need the development package (`libxml2-dev` on Debian/Ubuntu).

## PETSc (optional)
You need [PETSc](https://www.mcs.anl.gov/petsc/) if you want to use parallel RBF mappings. If you don't need this feature, you may specify `petsc=off` when using SCons.

We require at least version 3.6.

### Option 1: Install PETSc through your package manager
In Debian/Ubuntu, install the packages `libpetsc3.6` and `petsc-dev`.

Then set the environment variables `PETSC_DIR` and `PETSC_ARCH` in your `~/.bashrc`. For *example*:
```
export PETSC_DIR=/usr/lib/petscdir/3.6.2/
export PETSC_ARCH=x86_64-linux-gnu-real
```

### Option 2: Build PETSc from source
If you prefer to install the most recent version from source, do the following:

1. Get it from http://www.mcs.anl.gov/petsc/download/index.html or using ```git clone -b maint https://bitbucket.org/petsc/petsc petsc```
2. Change into that directory and compile with or without debugging: ```./configure --with-debugging=0``` (disable debugging for optimal performance)
3. Use the make command like the configure script proposes, e.g.
```make PETSC_DIR=/data2/scratch/lindner/petsc PETSC_ARCH=arch-linux2-c-opt all```
Further documentation see: http://www.mcs.anl.gov/petsc/documentation/installation.html
4. Usage: You will need to add petsc to your dynamic linker search path (`LD_LIBRARY_PATH` on Linux or `DYLD_LIBRARY_PATH` on macOS). You may also need to set the `$PETSC_ARCH`.


Finally, in some cases you may need to have PETSc in your `CPATH`, `LIBRARY_PATH`, or `PYTHONPATH`. Here is an *example*:
   ```
   export PETSC_DIR=/path/to/petsc
   export PETSC_ARCH=arch-linux2-c-debug
   export LD_LIBRARY_PATH=$PETSC_DIR/$PETSC_ARCH/lib:$LD_LIBRARY_PATH
   export CPATH=$PETSC_DIR/include:$PETSC_DIR/$PETSC_ARCH/include:$CPATH
   export LIBRARY_PATH=$PETSC_DIR/$PETSC_ARCH/lib:$LIBRARY_PATH
   export PYTHONPATH=$PETSC_DIR/$PETSC_ARCH/lib
   ```

## Python (optional) 

You only need [Python](https://www.python.org/) if you want to use the Python action interface (only used for rare applications). If you don't need this feature, you may specify `python=off` when using SCons.

[SCons](Dependencies#scons) should have installed Python. Howewer, in order to use the Python interface, you also need to install NumPy and the header files for Python and NumPy. On Debian/Ubuntu, install the packages `python-numpy` and `python-dev`.

**Note:** you may specify custom paths for Python and NumPy, although **this is normally _not_ needed**, like this:
```
export PRECICE_PYTHON_LIB="python2.7"
export PRECICE_PYTHON_INC_PATH="/usr/include/python2.7/"
export PRECICE_NUMPY_INC_PATH="/usr/include/python2.7/numpy/"
```

## MPI (optional)

You can build preCICE without [MPI](https://en.wikipedia.org/wiki/Message_Passing_Interface#Official_implementations) in case of compatibility issues with a certain solver (e.g. a closed source solver with a binary-distributed MPI version, or when running on Windows). To do so, specify `mpi=off` when using SCons. In such a case, you can use TCP/IP sockets instead. This might, however, result in lower performance and is, therefore, not recommended if not necessary. 

Please note that OpenMPI does not fully support the MPI ports functionality. In case you link to OpenMPI, you cannot use MPI for the m2n communication of preCICE. Additionally, the tests for MPI Ports will fail. Read more in the [Tests Troubleshooting](https://github.com/precice/precice/wiki/Tests#troubleshooting).

Keep in mind that already [PETSc](Dependencies#petsc-optional) should have installed MPI. **Make sure that PETSc, preCICE, and your solvers are all compiled with the same MPI version!**