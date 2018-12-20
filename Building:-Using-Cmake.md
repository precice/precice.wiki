:construction: **This page is under construction!** :construction: 

**experimental!** As this feature is under development, we do not recommend building preCICE using cmake yet. Please refer to [our buildings instructions](https://github.com/precice/precice/wiki/Building), if you want to be on the safe side.

However, we strive to turn CMake into our default build system tool, which in turn is another step towards complying with the [xSDK Community Policies](https://figshare.com/articles/xSDK_Community_Installation_Policies_GNU_Autoconf_and_CMake_Options/4495133).

# A few Notes on CMake

* CMake is a tool for build system configuration.  
  It generates a chosen build system in the directory it was executed in.
  The build system to generate can be specified using the `-G` flag which defaults to `Makefile`.
  A list of all supported generators (e.g. for IDEs) can be found [here](https://cmake.org/cmake/help/latest/manual/cmake-generators.7.html#cmake-generators).
* Use the console tool `ccmake` or the gui `cmake-gui`for a more comfortable configuration.
* The generated build system automatically reconfigures cmake when necessary.
* It respects your environment variables `CXX`, `CXX_FLAGS`, ... during configuration.  
  Please use them to set your compiler and warning level of choice.
* Invoke `cmake` with `-DVariable=Value` to set the cmake-internal variable `Variable` to `Value`.  
  A complete list of variables recognised by cmake can be found [here](https://cmake.org/cmake/help/latest/manual/cmake-variables.7.html#cmake-variables-7).
* Use `-DCMAKE_BUILD_TYPE` to specify what type of build you would like `Debug, Release, RelWithDebInfo, MinSizeRel`  
  CMake will select appropriate flag for you (e.g. `-g`, `-O2`).
  Specifying no `BUILD_TYPE` results in an un-optimised non-debug build.
* The generated build system _knows_ where the source directory is.
  It is thus possible to have multiple configurations using the same (e.g. `build/debug/`, `build/release/`)
* Use `-DBUILD_SHARED_LIBS=ON` to build shared libraries.
* To use `ccache`or `distcc`with cmake please set the variable [CXX_COMPILER_LAUNCHER](https://cmake.org/cmake/help/latest/prop_tgt/LANG_COMPILER_LAUNCHER.html#prop_tgt:%3CLANG%3E_COMPILER_LAUNCHER).
* Use `-DCMAKE_INSTALL_PREFIX=/path/to/dir/` to specify the install prefix. Default is `/usr/local` on unix. [Read more](https://cmake.org/cmake/help/latest/variable/CMAKE_INSTALL_PREFIX.html)

# Preparation

1. `PRECICE_ROOT` is set. _(Not necessary, but it is convenient later on.)_
2. If used, PETSc environment variables are setup properly:
   * `PETSC_DIR`
   * `PETSC_ARCH`

# preCICE Configuration Options
2. `MPI=ON|OFF`  
   Setting `CXX=/../mpicxx` is usually recommended by the MPI developers.
1. `PETSC=ON|OFF`  
   Using PETSc requires `MPI=ON`
3. `PYTHON=ON|OFF`

# Configuring the Build

## Building
1. `cd` to the folder you want to generate the build system in (e.g. `~/dev/precice-builds/debug`)
2. `cmake -DMPI=ON -DPETSC=ON -DPYTHON=ON -DCMAKE_BUILD_TYPE=Debug $PRECIE_ROOT`
3. build using `make`, `make -j4`, or `make -j$(nproc)` (default generator is Makefile)

## Testing
### Using the `compileAndTest` script
4. create a symbolic link that links the build directory to `$PRECICE_ROOT/build/last`, by executing `$mkdir -p $PRECICE_ROOT/build && ln -s . $PRECICE_ROOT/build/last`. (workaround for [#217](https://github.com/precice/precice/issues/217)) **Todo:** This shortcut does not work on Ubuntu 16.04, as the link points to `.` and not to the `/tmp/tmp.XXXprecice`.
5. test your build by `cd $PRECICE_ROOT` and running `python3 tools/compileAndTest.py -t --run_test="\!@MPI_Ports" --run_test="\!MappingTests/PetRadialBasisFunctionMapping/Parallel/*"` (see [Troubleshooting](https://github.com/precice/precice/wiki/Tests#troubleshooting) for reasons, why certain tests are excluded)
**comment** If you do not want to create the symbolic link (step 6), you can also use the option `-b build` for changing the build folder that is used by `compileAndTest.py`.

### Direct
_This pollutes the build dir with event logs etc.._  
4. `mpirun -np 4 ./testprecice --run_test="\!@MPI_Ports" --run_test="\!MappingTests/PetRadialBasisFunctionMapping/Parallel/*"` (see [Troubleshooting](https://github.com/precice/precice/wiki/Tests#troubleshooting) for reasons, why certain tests are excluded)

## Installing
Run `make install` to install.
Be aware that the default prefix (set via `-DCMAKE_INSTALL_PREFIX=DIR`) is `/usr/local`.
Installing to that location usually requires root privileges.

## Troubleshooting

### PETSc could not be found

If you get a message like

```
PETSc could not be found.  Be sure to set PETSC_DIR and PETSC_ARCH.
  (missing: PETSC_EXECUTABLE_RUNS) (found suitable version "3.9.1", minimum required is "3.6")
```

then maybe you need to set your C++ compiler to the MPI wrapper (e.g. `mpicxx`). **Todo:** Check and extend.

---

Paramount **TLDR**
```
cd ~/dev/precice-build && cmake -DMPI=ON -DPETSC=ON -DPYTHON=ON -DCMAKE_BUILD_TYPE=Release -DCMAKE_INSTALL_PREFIX=~/software $PRECICE_ROOT && make -j $(nproc) && ./testprecice && mpirun -np 4 ./testprecice && make install
```
