## Table of contents

* [Main steps](#main-steps)
* [Debian packages](#debian-packages)
* [Troubleshooting](#troubleshooting)
* [General information on CMake](#general-information-on-cmake)
* [Linking to preCICE](#linking-to-preCICE)

## Main steps

1. Install the required [dependencies](Dependencies) and make sure you are using a recent CMake version.
   CMake versions can easily be added via the binaries [here](https://cmake.org/download/).

2. Download and unpack the [latest release](https://github.com/precice/precice/releases/latest) of preCICE (replace `x.y.z` with the actual version):
   ```sh
   wget https://github.com/precice/precice/archive/vx.y.z.tar.gz
   tar -xzvf vx.y.z.tar.gz
   cd precice-x.y.z
   ```
3. Use CMake to configure and build preCICE.
   See [CMake Options](#options) for a list of common options to use.
   ```sh
   mkdir build && cd build
   cmake -DBUILD_SHARED_LIBS=ON -DCMAKE_BUILD_TYPE=RelWithDebInfo ..
   make -j $(nproc)
   ```

4. To test preCICE, run `make test_base`
   This executes the base test set.

   To execute all tests, including tests known to hang or fail due to dependency issues, run `make test`.

5. To install preCICE to the prefix, run `make install`.
   You may have to add `<prefix>/lib/pkconfig` to your `PKG_CONFIG_PATH` in order for pkgconfig to be able to locate it.

## Options

The following options are important for configuring preCICE using CMake.
To set a variable, please pass it to CMake as follows:
```
$ cmake -DBUILD_SHARED_LIBS=ON -DMPI=ON $PRECICE_ROOT
```
where `$PRECICE_ROOT` is e.g. `..` in the "main steps" section.

We strongly recommend to build preCICE as a shared library!

Option               | Type    | Default      | Description
---                  | ---     | ---          | ---
BUILD_SHARED_LIBS    | Boolean | OFF          | Build as a shared library.
CMAKE_BUILD_TYPE     | String  | None         | Choose Debug, Release, or RelWithDebInfo.
CMAKE_INSTALL_PREFIX | Path    | `/usr/local` | The prefix used in the installation step.
MPI                  | Boolean | ON           | Build with MPI.
PETSC                | Boolean | ON           | Build with PETSc, requires MPI=ON.
PYTHON               | Boolean | ON           | Build support for python actions.
PRECICE_Packages     | Boolean | ON           | Enable package configuration.
PRECICE_InstallTest  | Boolean | ON           | Install `testprecice` and test configuration files.

## Debian packages

To generate Debian packages, make sure to set the following variables:
```
$ cmake -DPRECICE_Packages=ON \
        -DPRECICE_InstallTest=ON \
        -DCMAKE_INSTALL_PREFIX=/usr \
        $PRECICE_ROOT
$ make -j $(nproc) package
```
where `$PRECICE_ROOT` is e.g. `..` in the "main steps" section.

The directory should now contain a `.deb` package and the corresponding checksum file.
You can install this using your package manager (to be able to remove properly): `sudo apt install libprecicex.y.z.deb`

In case you want to remove, use your package manager: `sudo apt purge libprecicex.y.z` (replace `x.y.z` with your version)

### Ubuntu 16.04
One can ignore the unavailable Boost dependency using `dpkg` instead of `apt`:
```
#### Install with dpkg, ignoring boost
sudo dpkg -i --ignore-depends=libboost-dev,libboost-log-dev,libboost-thread-dev,libboost-system-dev,libboost-filesystem-dev,libboost-program-options-dev,libboost-test-dev ./libprecice1.3.0-xenial.deb

#### Check that it is installed correctly (should show "ii" in the beginning):
dpkg -l | grep precice

#### Remove (completely) with dpkg
sudo dpkg -P libprecice1.3.0
```
This, of course, requires that you have a working Boost installation elsewhere.

## Static library

To build preCICE as a static library, you can set `-DBUILD_SHARED_LIBS=OFF` or simply omit the option.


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
Check that the compiler is set to the compiler wrapper provided by your MPI distribution (e.g. with `CXX=mpicxx cmake [options]`). You may need to delete and recreate the `build` directory.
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

## General information on CMake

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

---

## Linking to preCICE

Depending on what build system your adapter/solver uses, linking to preCICE can differ, but it is very easy in every case. In every case, please include e.g. the `SolverInterface.hpp` file as `precice/SolverInterface.hpp`.

### Linking from CMake

Linking to preCICE from a CMake project is simple.
Use `find_package(precice)` and link `precice::precice` to your target:

```cmake
find_package(precice REQUIRED CONFIG)

add_executable(myTarget main.cpp)
target_link_libraries(myTarget PRIVATE precice::precice)
```

This works out-of-the-box if you installed preCICE using the debian package.

If you built preCICE and installed it into a custom prefix e.g. `~/software/`, you can set the following cmake option:
```
$ cmake CMAKE_PREFIX_PATH=~/software .
```

To use preCICE directly from its build directory, set the following cmake option:
```
$ cmake -Dprecice_DIR=/prefice/build/bir .
```

#### Static linking from CMake

__This is not recommended by the preCICE developers!__

Static linking in CMake requires you to provide all transitive dependencies of the preCICE, which __includes private dependencies__!
Meaning that you have to find and provide the requested targets in your `CMakeLists.txt`.

See our `CMakeLists.txt` in order see how we discovered them.

### Linking from Autotools

Linking to preCICE from a GNU Autotools project is similarly simple. Just use the following in your `configure.ac` file:

```
PKG_CHECK_MODULES(preCICE, libprecice)
```

:construction: More steps may be needed.

### Linking from Make or other scripts

The recommended way to link preCICE to another project is by embedding pkg-config commands into a building script/Makefile to extract the necessary flags from the generated `liprecice.pc` file.

Use the following 2 commands to fetch necessary flags:
```
pkg-config --cflags libprecice
pkg-config --libs   libprecice
```

These two commands should return (if the paths are not already known by the system):
```
-I/path/to/include
-L/path/to/lib -lprecice
```

You can use backticks to evaluate a command and use its result in your script, for example: 
```
CFLAGS = `pkg-config --cflags libprecice`
```
The syntax to do the same in a Makefile is:
```
CFLAGS = $(shell pkg-config --cflags libprecice)
```

If you built preCICE and installed it into a custom prefix e.g. `~/software/`, you need to set the following environment variable first:
```
$ export PKG_CONFIG_PATH="~/software/lib/pkgconfig"
```
Now you can use `pkg-config` to extract the necessary flags.

#### Static linking from Make or other scripts

This is __not supported__ by the preCICE developers.

You can link using `-lprecice` and add the necessary library flags of the dependencies.

We hope to support this via `pkgconfig` in the future.

### Troubleshooting

#### `SolverInterface.hpp` cannot be found

There are two reasons you may be getting this error:
* `pkg-config` could not find a `libprecice.pc` file (read the next paragraph)
* you are including the file as `SolverInterface.hpp` and not as `precice/SolverInterface.hpp`

#### The `SolverInterfaceC.h` cannot be found

If you are using the C bindings, please note that they are now installed in `[prefix]/include/precice/`, alongside the C++ headers. If your code includes e.g. `precice/bindings/c/SolverInterfaceC.h`, please update this to `precice/SolverInterfaceC.h`.

#### libprecice cannot be found (during building)

If you installed preCICE in a path not known by your compiler/linker, pkg-config will try to locate the file `libprecice.pc` and extract the necessary information. However, pkg-config only looks in specific places (usually in `/usr/lib/pkgconfig`, but *not* e.g. in `/usr/local/lib/pkgconfig`). Before building, you need to set the path where pkg-config can find this file, e.g. with:
```
PKG_CONFIG_PATH=/path/to/lib/pkgconfig [make or anything else]
```

#### libprecice cannot be found (at runtime)

If you built preCICE (as a shared library) in a non-standard path, pkg-config only helps during building. At runtime, libprecice will not be discoverable, unless you e.g. include this path in your `LD_LIBRARY_PATH`.