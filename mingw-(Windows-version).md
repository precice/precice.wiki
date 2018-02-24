
# 1. Download msys2 installer
* [msys2](http://www.msys2.org)
# 2. Install msys2, selecting the packages necessary to compile the source code

Start mingw64 shell and use pacman package manager to download and install required packages:

```
pacman -S mingw-w64-x86_64-toolchain
pacman -S mingw-w64-x86_64-boost
pacman -S mingw-w64-x86_64-libxml2
pacman -S mingw-w64-x86_64-eigen3
pacman -S scons
```
and 
```
pacman -S base-devel
```
or (the necessary part from base-devel)
```
pacman -S autoconf
pacman -S automake-wrapper
```

Needed packages for solvers (CalculiX, SU2):
```
pacman -S mingw-w64-x86_64-cmake
pacman -S mingw-w64-x86_64-perl
pacman -S mingw-w64-x86_64-make
pacman -S mingw-w64-x86_64-yaml-cpp
```

# 3. Download the source code into a directory within 
```
msys64/mingw64/usr/local
```

# 4. Build from source

### Compilation preCICE (MPI disable)
```
scons compiler=g++ petsc=no python=no mpi=no build=release spirit2=no platform=mingw -j6
```

### Compilation preCICE (MPI enable)

Install Microsoft MPI (MS-MPI): [MS-MPI](http://www.math.ucla.edu/~wotaoyin/windows_coding.html)

```
scons compiler=g++ petsc=no python=no build=release spirit2=no platform=mingw -j6
```

# 5. Depends
* CalculiX Makefile:




