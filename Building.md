## Table of contents
* [Main steps](Building#main-steps)
* [Using SCons](Building#using-scons)
* [Targets](Building#targets)
* [Linking preCICE](Building#linking-precice)

These are the building instructions for Linux and macOS. There are also some [instructions for Windows (experimental)](https://github.com/precice/precice/wiki/mingw-(Windows-version)).

## Main steps

1. Install the required [dependencies](Dependencies) and make sure your environment is set appropriately (e.g. open a new terminal).
2. Download and unpack the [latest release](https://github.com/precice/precice/releases/latest) of preCICE (replace `x.y.z` with the actual version):
   ```
   wget https://github.com/precice/precice/archive/vx.y.z.tar.gz
   tar -xzvf vx.y.z.tar.gz
   cd precice-x.y.z
   ```
3. This directory is your `PRECICE_ROOT`. Get the absolute path with `pwd` and add it in your environment. 

   For example, edit your `~/.bashrc` file and add at the end:
   ```
   # preCICE
   export PRECICE_ROOT="/path/to/precice"
   ```
   Afterwards, run `source ~/.bashrc` to reload it.
4. Use SCons to build preCICE, for example:
   ```
   scons compiler=mpicxx petsc=yes python=no -j 1 solib tests
   ```
   This will only build the (most commonly used) shared object and testing [targets](Building#targets), in order to reduce the building time and RAM/storage usage. You can further reduce the building time (but increase the RAM usage) by using more threads for the building ([see below for more](Building#using-scons)).
5. After building successfully (optional but recommended):

   5.1. Run the tests: 
   ```
   ./tools/compileAndTest.py -b
   ```
   Only for the tests you need Python 3 and you can find [more information about Tests here](Tests).
   
   5.2. Add `$PRECICE_ROOT/build/last` to your dynamic library path ([see below for more](Building#linking-precice)).

For any problems, [let us know](http://www.precice.org/resources/#contact)! Please provide us with exact error messages and information about your platform, how you built the dependencies, and the parameters that you are using with SCons.

## Using SCons
When executing `scons`, the script `SConstruct` is executed, using the default configuration. A list of the available options is printed in the beginning of the output.

In order to change the default options (e.g. to set the compiler to mpicxx, in order to use the `mpi.h` library), you can call SCons like this:

```
scons compiler=mpicxx
```

In the `develop` branch of preCICE, `mpicxx` is set as the default compiler and is going to be the default in future releases.

You can set boolean options (e.g. PETSc, Python) like this:

```
scons petsc=no python=no 
``` 

In order to make the building faster on a multi-core system, you may also use the `-j` flag, as e.g. `scons -j 4`. This will use four threads for the compilation (and also more memory - monitor the memory usage!). You may also skip building some targets.

An additional way to save storage is to disable the debuging functionality:

```
scons build=release
```

However, keep in mind that building preCICE with `build=debug` (default) is highly recommended in the prototyping phase of a simulation.

If you want to make a clean re-install, you may simply remove the `build` directory.

## Targets
preCICE builds four different targets: 

|Target | Filename | Meaning |
|---|---|---|
|`solib`| `libprecice.so` (Linux) or `libprecice.dylib` (macOS)| shared/dynamic preCICE library|
|`staticlib`| `libprecice.a` | static preCICE library|
|`bin`| `binprecice`| preCICE binary to run T-ARCH tests (deprecated), generate the XML reference, run the coupling server (deprecated)|
|`tests`| `testprecice`| test binary to run Boost tests|

Furthermore, preCICE creates a symbolic link `build/last` that points to the latest build (target `symlink`).

By default, preCICE builds all the aforementioned targets. In most of the cases, building only the shared library is enough, while building and running tests is recommended. To save time and storage, you can only build the targets you need by calling, for example:
```
scons solib tests  
```

In the `develop` branch of preCICE, the `staticlib` and the `bin` targets are ommited by default.

## Linking preCICE
If you are using preCICE as a **dynamic library**, be sure to add the library location to your dynamic library path.

On Linux:
```
export LD_LIBRARY_PATH=$LD_LIBRARY_PATH:$PRECICE_ROOT/build/last/
```

On macOS:
```
export DYLD_LIBRARY_PATH=$DYLD_LIBRARY_PATH:$PRECICE_ROOT/build/last/
```

If you are using preCICE as a **static library**, make sure to further link all the [preCICE dependencies](Dependencies) to your code. A common case for this is Fortran codes. For example, you may need to add the following flags at compilation time:

```
-lprecice -lpetsc -lstdc++ -lmpi_cxx -L -lrt -lboost_log -lboost_log_setup -lboost_thread -lboost_system -lboost_filesystem -lboost_program_options -lpthread -lpython2.7 -lxml2
```
