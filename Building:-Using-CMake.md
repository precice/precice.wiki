:construction: **This page is under construction!** :construction: 

**experimental!** As this feature is under development, we do not recommend building preCICE using cmake yet. Please refer to [our buildings instructions](https://github.com/precice/precice/wiki/Building), if you want to be on the safe side.

However, we strive to turn CMake into our default build system tool, which in turn is another step towards complying with the [xSDK Community Policies](https://figshare.com/articles/xSDK_Community_Installation_Policies_GNU_Autoconf_and_CMake_Options/4495133).

# Summary

In order to build preCICE, you need to first install some [dependencies](Dependencies). Afterwards:
* Get a recent version of [CMake](https://cmake.org/).
* Create a build dir within the preCICE dir: `mkdir build && cd build`
* Configure with sensible defaults: `cmake -DBUILD_SHARED_LIBS=ON -DPETSC=OFF ..` (**TODO:** [disable PETSc by default](https://github.com/precice/precice/issues/283))
* Build: `make -j 4`
* Make package: `make package`
* Install with your package manager (to be able to remove properly): `sudo apt install ./libprecice1.3.0-bionic.deb`
* Tell the user which paths to set when installing preCICE into an alternative directory. In contrast to the SCons build the preCICE files do not end up in one directory, but we get `bin/`, `include/`, `lib/`, `share/` directories.

In case you want to remove, use your package manager: `sudo apt purge libprecicex.y.z` (replace `x.y.z` with your version)

**TODO:** Move these notes:

Ubuntu 16.04: One can ignore the unavailable Boost dependency using `dpkg` instead of `apt`:
```
# Install with dpkg, ignoring boost
sudo dpkg -i --ignore-depends=libboost-dev,libboost-log-dev,libboost-thread-dev,libboost-system-dev,libboost-filesystem-dev,libboost-program-options-dev,libboost-test-dev ./libprecice1.3.0-xenial.deb

# Check that it is installed correctly (should show "ii" in the beginning):
dpkg -l | grep precice

# Remove (completely) with dpkg
sudo dpkg -P libprecice1.3.0
```
This, of course, requires that you have a working Boost installation elsewhere.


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

1. `PRECICE_ROOT` is set. _(Only necessary for running tests, but it is also convenient later on.)_
2. If used, PETSc environment variables are setup properly:
   * `PETSC_DIR`
   * `PETSC_ARCH`

# preCICE Configuration Options
2. `MPI=ON|OFF`  
   Setting `CXX=mpicxx` is usually recommended by the MPI developers, but not by cmake.
1. `PETSC=ON|OFF`  
   Using PETSc requires `MPI=ON`
3. `PYTHON=ON|OFF`

# Configuring the Build

## Building
1. `cd` to the folder you want to generate the build system in (e.g. `~/dev/precice-builds/debug`)
2. `cmake -DMPI=ON -DPETSC=ON -DPYTHON=ON -DCMAKE_BUILD_TYPE=Debug $PRECICE_ROOT`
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

There are multiple problems than can lead to FindPETSc failing:

1) `PETSC_DIR`and `PETSC_ARCH` not set, or set incorrectly.  
   In this case, FindPETSc fails **before** running tests.
2) Compiler CXX not set to the compiler wrapper provided by your MPI distribution.  
   In this case, FindPETSc fails **after** running tests.


#### Tests fail

The end of your log output looks like this:
```
-- petsc_lib_dir /.../.../.../petsc/arch-linux2-c-debug/lib
-- Recognized PETSc install with single library for all packages
-- Performing Test MULTIPASS_TEST_1_petsc_works_minimal
-- Performing Test MULTIPASS_TEST_1_petsc_works_minimal - Failed
-- Performing Test MULTIPASS_TEST_2_petsc_works_allincludes
-- Performing Test MULTIPASS_TEST_2_petsc_works_allincludes - Failed
-- Performing Test MULTIPASS_TEST_3_petsc_works_alllibraries
-- Performing Test MULTIPASS_TEST_3_petsc_works_alllibraries - Failed
-- Performing Test MULTIPASS_TEST_4_petsc_works_all
-- Performing Test MULTIPASS_TEST_4_petsc_works_all - Failed
-- PETSc could not be used, maybe the install is broken.
CMake Error at /.../.../.../.../cmake/share/cmake-3.10/Modules/FindPackageHandleStandardArgs.cmake:137 (message):
  PETSc could not be found.  Be sure to set PETSC_DIR and PETSC_ARCH.
  (missing: PETSC_EXECUTABLE_RUNS) (found suitable version "3.10.2", minimum
  required is "3.6")
Call Stack (most recent call first):
  /.../.../.../.../cmake/share/cmake-3.10/Modules/FindPackageHandleStandardArgs.cmake:378 (_FPHSA_FAILURE_MESSAGE)
  tools/cmake-modules/FindPETSc.cmake:343 (find_package_handle_standard_args)
  CMakeLists.txt:60 (find_package)

-- Configuring incomplete, errors occurred!
See also "/.../.../CMakeFiles/CMakeOutput.log".
See also "/.../.../CMakeFiles/CMakeError.log".
```

In this case the library, includes, etc. were found, however, the tests do not compile.
Check that the compiler is set to the compiler wrapper provided by your MPI distribution.
For further information check the log file `./CMakeFiles/CMakeError.log` for the error thrown by the compiler invocation.

#### No tests run

The end of your log output looks like this:
```
CMake Error at /.../.../.../.../cmake/share/cmake-3.10/Modules/FindPackageHandleStandardArgs.cmake:137 (message):
  PETSc could not be found.  Be sure to set PETSC_DIR and PETSC_ARCH.
  (missing: PETSC_INCLUDES PETSC_LIBRARIES PETSC_EXECUTABLE_RUNS) (Required
  is at least version "3.6")
Call Stack (most recent call first):
  /.../.../.../.../cmake/share/cmake-3.10/Modules/FindPackageHandleStandardArgs.cmake:378 (_FPHSA_FAILURE_MESSAGE)
  tools/cmake-modules/FindPETSc.cmake:343 (find_package_handle_standard_args)
  CMakeLists.txt:60 (find_package)


-- Configuring incomplete, errors occurred!
See also "/.../.../CMakeFiles/CMakeOutput.log".
See also "/.../.../CMakeFiles/CMakeError.log".
```

In this case, the FindPETSc module cannot locate PETSc.
* Check the values of `PETSC_DIR` and `PETSC_ARCH`.
* Make sure `ls $PETSC_DIR/$PETSC_ARCH/include` does not result in an error.

---

Paramount **TLDR**
```
cd ~/dev/precice-build && cmake -DMPI=ON -DPETSC=ON -DPYTHON=ON -DCMAKE_BUILD_TYPE=Release -DCMAKE_INSTALL_PREFIX=~/software $PRECICE_ROOT && make -j $(nproc) && ./testprecice && mpirun -np 4 ./testprecice && make install
```
