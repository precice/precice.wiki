### Main Steps

1. Clone the preCICE [Git](https://git-scm.com/) repository and make sure you are in the master branch:
   ```
   git clone https://github.com/precice/precice.git
   cd precice
   git checkout master
   ```
   Alternatively, download and unpack the [latest release](https://github.com/precice/precice/releases/latest).

2. Install [Boost](http://www.boost.org/) (see below).
3. Get Python (2.x) with NumPy from http://www.python.org/ and http://www.numpy.org/ or install it using your package manager.
4. Get SCons from http://www.scons.org/ or install it using your package manager.
5. Install [Eigen](http://eigen.tuxfamily.org/), or download and include it in the preCICE source directory (see below).
6. Go into the cloned repository and type ```scons```, this will start a first attempt to build which will probably fail.
7. Check whether the displayed build options and environment variables are suitable for your installation. Adapt them as needed, see also the next section.
8. You can switch off dependencies if you do not need certain functionality, such as [PETSc](https://www.mcs.anl.gov/petsc/) or Python (see below).
9. Again, call ```scons``` with desired options and exported environment variables. If you keep struggling, you may ask for help on the [preCICE mailing list](https://mailman.informatik.uni-stuttgart.de/mailman/listinfo/precice). 
10. Set the `PRECICE_ROOT` environment variable to point to the path of the cloned repository (e.g. add `export PRECICE_ROOT="/path/to/precice"` in your `~/.bashrc` and then run `source ~/.bashrc`).
11. Add `/path/to/precice/build/last` to your dynamic library path, if needed (see below).
12. Once compilation was successful, try to run the tests `./tools/compileAndTest.py -b`. Only for the tests you need Python 3 and you can find more information about them [here](Tests).

**Note:** If you are using the GCC compiler, at least version 5 is required to compile the latest versions of preCICE in the `develop` branch. For the releases you can still use older GCC versions.

In order to **upgrade** preCICE to a newer version, run `git pull` and then execute `scons` with your preferred options. You may also run the tests again.

### Targets
preCICE builds four different targets. 

|Name | Abbreviation | Meaning |
|---|---|---|
|libprecice.a |staticlib| static preCICE library|
|libprecice.so (or libprecice.dylib on macOS)|solib| dynamic preCICE library|
|binprecice|bin| preCICE binary to run T-ARCH tests (deprecated), generate xml reference, run coupling server (deprecated)|
|testprecice|tests| test binary to run BOOST tests|

Furthermore, preCICE creates a symbolic link `build/last` that points to the latest build (target `symlink`). 
You can only build specific targets (to save time) by calling e.g. 
```
scons solib symlink  
```
### Using SCons
When typing `scons`, the script `SConstruct` is executed, using the default configuration. In order to change the options (e.g. the compiler to mpicxx, in order to use the `mpi.h` library), you can call SCons like this:

```
scons compiler=mpicxx
```

You can set boolean options (e.g. PETSc, Python) like this:

```
scons petsc=no python=no 
``` 

In order to make the building faster on a multi-core system, you may also use the `-j` flag, as e.g. `scons -j 4`.

### Dependency: Eigen
preCICE uses [Eigen](http://eigen.tuxfamily.org/) for linear algebra computations. Eigen is a header-only library, i.e. it's completely being compiled into preCICE. Usually it's available in your distribution's package managers. If it's installed you may need to set the ```CPLUS_INCLUDE_PATH``` environment variable for compilation, like that: ```CPLUS_INCLUDE_PATH="/usr/include/eigen3" scons [...]```.
If it's not installed you can simply download and extract the ```Eigen``` subfolder into Precice ```src/``` directory.

### Dependency: Boost
Boost versions from 1.60.0 to 1.65 are supported. If you use at least Ubuntu 16.10, you get a suitable version through your distribution: `apt-get install libboost-dev`. If you install boost from scratch, you might save some time by restricting the building to the libraries preCICE actually needs:
 * `boost_log`
 * `boost_log_setup`
 * `boost_thread` 
 * `boost_system` 
 * `boost_filesystem` 
 * `boost_program_options` 
 * `boost_unit_test_framework`

Here is an example for Ubuntu 16.04 and Boost 1.65:
1. [Download](http://www.boost.org/users/download/) and extract Boost into any directory. Switch to that directory.
2. Prepare the installation, selecting only the libraries that need to be built. We will later move these files to the system directory `/usr/local`. Execute: `./bootstrap --with-libraries=log,thread,system,filesystem,program_options,test --prefix=/usr/local`.
3. Install the libraries. Since `/usr/local` is a system directory, we need root access: `sudo ./b2 install`. This will copy the libraries to `/usr/local/lib` and the headers to `/usr/local/include`.
For more information, please refer to the "[Getting Started](http://www.boost.org/doc/libs/1_65_1/more/getting_started/unix-variants.html#easy-build-and-install)" instructions of Boost.

If you do not have root access, choose another prefix and set the appropriate environment variables:
```
# ==== boost ====
BOOST_ROOT=$HOME/software/boost
export LIBRARY_PATH=$BOOST_ROOT/lib:$LIBRARY_PATH
export LD_LIBRARY_PATH=$BOOST_ROOT/lib:$LD_LIBRARY_PATH
export CPLUS_INCLUDE_PATH=$BOOST_ROOT/include:$CPLUS_INCLUDE_PATH
```

Note: You may already have an older version, e.g. as part of a solver installation (e.g. OpenFOAM). Be cautious, as auto-removing the old version may uninstall your solver. 

### Dependency: libxml2
preCICE uses libxml2 for parsing the configuration file. Most likely, the library is already installed. If you compile preCICE, you also need the development package (```libxml2-dev``` on Debian/Ubuntu).

### Optional dependency: PETSc
You need [PETSc](https://www.mcs.anl.gov/petsc/) if you want to use parallel RBF mappings. We require at least version 3.6.

#### Option 1: Install PETSc from your package manager
1. Install PETSc: in Debian/Ubuntu, install the packages `libpetsc3.6` and `petsc-dev`.
2. Set the environment variables `PETSC_DIR` and `PETSC_ARCH` in your `~/.bashrc`. For *example*:
```
export PETSC_DIR=/usr/lib/petscdir/3.6.2/
export PETSC_ARCH=x86_64-linux-gnu-real
```

#### Option 2: Install PETSc from source
If you prefer to install the most recent version from source, do the following:

1. Get it from http://www.mcs.anl.gov/petsc/download/index.html or using ```git clone -b maint https://bitbucket.org/petsc/petsc petsc```
2. Change into that directory and compile with or without debugging: ```./configure --with-debugging=0``` (disable debugging for optimal performance)
3. Use the make command like the configure script proposes, e.g.
```make PETSC_DIR=/data2/scratch/lindner/petsc PETSC_ARCH=arch-linux2-c-opt all```
Further documentation see: http://www.mcs.anl.gov/petsc/documentation/installation.html
4. Usage: You will need to add petsc to your dynamic linker search path:
```export LD_LIBRARY_PATH="$LD_LIBRARY_PATH:$PETSC_DIR/$PETSC_ARCH/lib"``` (or ```DYLD_LIBRARY_PATH="$DYLD_LIBRARY_PATH:$PETSC_DIR/$PETSC_ARCH/lib"``` on macOS). You may also need to first set the `$PETSC_ARCH`, e.g. with
```export PETSC_ARCH=arch-linux2-c-opt```.

#### Option 3: Compile preCICE without PETSc
If you do not want to use PETSc, use ```petsc=off``` as argument to SCons when compiling precice.

### Further optional dependencies: 
* *Python*: You only need Python if you want to use the Python action interface (only used for rare applications). 
* *MPI*: You can build preCICE without MPI in case of compatibility issues with a certain solver (e.g. a closed source solver with a binary-distributed MPI version or running on Windows). In such a case, you can use TCP/IP sockets instead. This might, however, result in lower performance and is, therefore, not recommended if not necessary. Please note that OpenMPI does not fully support the MPI ports functionality. In case you link to OpenMPI, you cannot use MPI for the m2n communication of preCICE.    

### Linking preCICE ###
If you use preCICE as a dynamic library, be sure to add the library location to your dynamic library path: 
```
export LD_LIBRARY_PATH=$LD_LIBRARY_PATH:$PRECICE_ROOT/build/last/
```
On macOS:
```
export DYLD_LIBRARY_PATH=$DYLD_LIBRARY_PATH:$PRECICE_ROOT/build/last/
```
If you use preCICE as a static library, be sure to further link all preCICE dependencies to your code. For a Fortran code, you might need e.g.
```
-lprecice -lpetsc -lstdc++ -lmpi_cxx -L -lrt -lboost_log -lboost_log_setup -lboost_thread -lboost_system -lboost_filesystem -lboost_program_options -lpthread -lpython2.7 -lxml2
```