:warning: Since preCICE v1.4.0, we consider building with SCons deprecated, although it still works with preCICE 1.x. [Please consider using CMake instead.](https://github.com/precice/precice/wiki/Building:-Using-CMake) We completely dropped SCons support in preCICE v2.0.0. :warning: 

## Table of contents
* [Main steps](#main-steps)
* [Using SCons](#using-scons)
* [Targets](#targets)
* [Linking preCICE](#linking-precice)

These are the building instructions for Linux. There are also some [instructions for Windows (experimental)](https://github.com/precice/precice/wiki/mingw-(Windows-version)).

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
4. Use SCons to build preCICE, for example run `scons` (default options) or explicitly specify what you need:
   ```
   scons petsc=yes -j 1
   ```
   This will only build the (most commonly used) shared object and testing [targets](Building#targets), in order to reduce the building time and RAM/storage usage. You can further reduce the building time (but increase the RAM usage) by using more threads for the building ([see below for more](Building#using-scons)).
5. After building successfully (optional but recommended):

   5.1. Run the tests: 
   ```
   ./tools/compileAndTest.py -t
   ```
   Only for the tests you need Python 3 and you can find [more information about Tests and current known issues here](Tests).
   
   5.2. Add `$PRECICE_ROOT/build/last` to your dynamic library path ([see below for more](Building#linking-precice)).

For any problems, [let us know](https://www.precice.org/resources/#contact)! Please provide us with exact error messages and information about your platform, how you built the dependencies, and the parameters that you are using with SCons.

We would also be very glad if you could [give us some feedback](https://precice.typeform.com/to/IeiyKF)!

## Using SCons
When executing `scons`, the script `SConstruct` is executed, using the default configuration. A list of the available options is printed in the beginning of the output.

In order to change the default options (e.g. to change the compiler), you can call SCons like this:

```
scons compiler=mpicxx
```

Since preCICE v1.1.0, `mpicxx` is set as the default compiler. In previous versions, it was `g++`.

You can set boolean options (e.g. PETSc, Python) like this:

```
scons petsc=no python=no 
``` 

In order to make the building faster on a multi-core system, you may also use the `-j` flag, as e.g. `scons -j 4`. This will use four threads for the compilation (and also more memory - monitor the memory usage!). You may also skip building some targets.

An additional way to save storage is to disable the debuging functionality:

```
scons build=Release
```

However, keep in mind that building preCICE with `build=Debug` (default) is highly recommended in the prototyping phase of a simulation.

**Note:** before preCICE v1.1.0, the `Release` and `Debug` were named `release` and `debug`. Now both variants are accepted, but the lowercase is deprecated.

If you want to make a clean re-install, you may simply remove the `build` directory. SCons also creates some temporary cache files and directories, such as `.sconf_temp/` and `.sconsign.dblite`.

## Targets
preCICE builds four different targets: 

|Target | Filename | Meaning |
|---|---|---|
|`solib`| `libprecice.so` | shared/dynamic preCICE library|
|`staticlib`| `libprecice.a` | static preCICE library|
|`bin`| `binprecice`| preCICE binary to run T-ARCH tests (deprecated), generate the XML reference, run the coupling server (deprecated)|
|`tests`| `testprecice`| test binary to run Boost tests|

Furthermore, preCICE creates a symbolic link `build/last` that points to the latest build (target `symlink`). (only when building with scons)

Since preCICE v1.1.0, preCICE builds only `solib`, `tests`, and `symlink` by default. In most of the cases, building only the shared library is enough, while building and running tests is recommended. To save time and storage, you can only build the targets you need, by calling, for example:
```
scons solib symlink
```

## Linking preCICE
If you are using preCICE as a **dynamic library**, be sure to add the library location to your dynamic library path.

On Linux:
```
export LD_LIBRARY_PATH=$LD_LIBRARY_PATH:$PRECICE_ROOT/build/last/
```

If you are using preCICE as a **static library**, make sure to further link all the [preCICE dependencies](Dependencies) to your code. A common case for this is Fortran codes. For example, you may need to add the following flags at compilation time:

```
-lprecice -lpetsc -lstdc++ -lmpi_cxx -L -lrt -lboost_log -lboost_log_setup -lboost_thread -lboost_system -lboost_filesystem -lboost_program_options -lpthread -lpython2.7 -lxml2
```

Please adjust this line depending on the solver's language and preCICE build options.
