**Note:** here it is assumed that you installed a binary package or built preCICE with CMake and installed it.

Depending on what build system your adapter/solver uses, linking to preCICE can differ, but it is very easy in every case. In any case, please include e.g. the `SolverInterface.hpp` file as `precice/SolverInterface.hpp`.

## Table of contents

* [Linking from CMake](Linking-to-preCICE#linking-from-cmake)
* [Linking from Autotools](Linking-to-preCICE#linking-from-autotools)
* [Linking from Make or other scripts](Linking-to-preCICE#linking-from-make-or-other-scripts)
* [Troubleshooting](Linking-to-preCICE#troubleshooting)

## Linking from CMake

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

### Static linking from CMake

__This is not recommended by the preCICE developers!__

Static linking in CMake requires you to provide all transitive dependencies of the preCICE, which __includes private dependencies__!
Meaning that you have to find and provide the requested targets in your `CMakeLists.txt`.

See our `CMakeLists.txt` in order see how we discovered them.

## Linking from Autotools

Linking to preCICE from a GNU Autotools project is similarly simple. Just use the following in your `configure.ac` file:

```
PKG_CHECK_MODULES(preCICE, libprecice)
```

This will extract the `CFLAGS` and `LIBS` into `preCICE_CFLAGS` and `preCICE_LIBS`, which you can then use in your `Makefile.am` as:

```
my_cxx_flags += @preCICE_CFLAGS@
my_ldadd += @preCICE_LIBS@
```

## Linking from Make or other scripts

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

### Static linking from Make or other scripts

This is __not supported__ by the preCICE developers.

You can link using `-lprecice` and add the necessary library flags of the dependencies.

We hope to support this via `pkgconfig` in the future.

## Troubleshooting

### `SolverInterface.hpp` cannot be found

There are two reasons you may be getting this error:
* `pkg-config` could not find a `libprecice.pc` file (read the next paragraph)
* you are including the file as `SolverInterface.hpp` and not as `precice/SolverInterface.hpp`

### `SolverInterfaceC.h` cannot be found

If you are using the C bindings, please note that they are now installed in `[prefix]/include/precice/`, alongside the C++ headers. If your code includes e.g. `precice/bindings/c/SolverInterfaceC.h`, please update this to `precice/SolverInterfaceC.h`.

### libprecice cannot be found (during building)

If you installed preCICE in a path not known by your compiler/linker, pkg-config will try to locate the file `libprecice.pc` and extract the necessary information. However, pkg-config only looks in specific places (usually in `/usr/lib/pkgconfig`, but *not* e.g. in `/usr/local/lib/pkgconfig`). Before building, you need to set the path where pkg-config can find this file, e.g. with:
```
PKG_CONFIG_PATH=/path/to/lib/pkgconfig [make or anything else]
```

### libprecice cannot be found (at runtime)

If you built preCICE (as a shared library) in a non-standard path, pkg-config only helps during building. At runtime, libprecice will not be discoverable, unless you e.g. include this path in your `LD_LIBRARY_PATH`.