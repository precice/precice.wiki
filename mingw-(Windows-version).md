Using preCICE on Windows is considered experimental, as it is primarily used on Linux systems. Read the [building instructions for Linux](Building).

See also [this issue](https://github.com/precice/precice/issues/94) and changed files: [Patch_1.4.0](https://github.com/precice/precice/files/2940747/Patch_1.4.0.zip)

older patches: [v1.0.3](https://github.com/precice/precice/files/1741552/precice_changes.zip), [v1.1.1](https://github.com/precice/precice/files/1929123/Patch_1.1.1.zip), [v1.2.0](https://github.com/precice/precice/files/2250927/Patch_1.2.0.zip) or [v1.3.0](https://github.com/precice/precice/files/2696516/Patch_1.3.0.zip). 

Thanks, [Rafal](https://github.com/3rav), for providing this.

UPDATE: Since version 1.6.1 no modifications to the source code are required for cmake (mingw64).

# 1. Download msys2 installer
* [msys2](http://www.msys2.org)
# 2. Install msys2, selecting the packages necessary to compile the source code

Start mingw64 shell and use pacman package manager to download and install required packages.

You can download the built package in msys (https://github.com/msys2/MINGW-packages/tree/master/mingw-w64-precice): 
```
pacman -S mingw-w64-x86_64-precice
```
or compile from scratch:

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

### 4.1 Scons:

### Compilation preCICE (MPI disable)
```
scons compiler=g++ petsc=no python=no mpi=no build=Release spirit2=no platform=mingw -j6
```

### Compilation preCICE (MPI enable)

Install Microsoft MPI (MS-MPI): [MS-MPI](http://www.math.ucla.edu/~wotaoyin/windows_coding.html)

```
scons compiler=g++ petsc=no python=no build=Release spirit2=no platform=mingw -j6
```

### 4.2 cmake for 1.6.1 version (**recommended**):
```
cmake -G "MSYS Makefiles" -DCMAKE_CXX_STANDARD_LIBRARIES=-lws2_32 -DBUILD_SHARED_LIBS=OFF -DCMAKE_BUILD_TYPE=Release -DMPI=OFF -DPETSC=OFF -DPYTHON=OFF -DCMAKE_INSTALL_PREFIX=/mingw64
```

### 4.2.1 cmake for 2.0.0 version (**recommended**):
```
cmake -G "MSYS Makefiles" -DCMAKE_CXX_STANDARD_LIBRARIES=-lws2_32 -DBUILD_SHARED_LIBS=OFF -DCMAKE_BUILD_TYPE=Release -DPRECICE_MPICommunication=OFF -DPRECICE_PETScMapping=OFF -DPRECICE_PythonActions=OFF -DCMAKE_INSTALL_PREFIX=/mingw64
```

***

# 5. Depends
* CalculiX Makefile:
```
# Specify the locations of: the original CCX source, SPOOLES and ARPACK
CCX             = $(HOME)/PathTo/CalculiX/ccx_2.13/src
SPOOLES         = $(HOME)/PathTo/SPOOLES
ARPACK          = $(HOME)/PathTo/ARPACK
PRECICE_ROOT    = $(HOME)/PathTo/preCICE

# Specify where to store the generated .o files
OBJDIR 		= bin

# Includes and libs
INCLUDES = \
	-I./ \
	-I./adapter \
	-I$(CCX) \
	-I$(SPOOLES) \
	-I$(PRECICE_ROOT)/src \
    	-I$(ARPACK)

LIBS = \
	$(SPOOLES)/MT/src/spoolesMT.a \
	$(SPOOLES)/spooles.a \
	$(ARPACK)/libarpack_x64.a \
    	-L$(PRECICE_ROOT)/build/last -lprecice \
    	-lboost_log-mt.dll \
	-lboost_log_setup-mt.dll \
	-lboost_thread-mt.dll \
	-lboost_system-mt.dll \
	-lboost_filesystem-mt.dll \
	-lboost_program_options-mt.dll

LIBS += -static -lstdc++ -lmsmpi -lyaml-cpp -lxml2 -liconv -lz -llzma -lws2_32

CFLAGS = -Wall -O3 -fopenmp $(INCLUDES) -DARCH="Linux" -DSPOOLES -DARPACK -DMATRIXSTORAGE -DUSE_MT=1 -DNETWORKOUT
FFLAGS = -Wall -O3 -fopenmp $(INCLUDES)

CC = gcc 
CXX = g++
FC = gfortran

# Include a list of all the source files
include Makefile.inc
SCCXMAIN = ccx_2.13.c

# Append additional sources
SCCXC += nonlingeo_precice.c CCXHelpers.c PreciceInterface.c
SCCXF += getflux.f getkdeltatemp.f

# Source files in this folder and in the adapter directory
$(OBJDIR)/%.o : %.c
	$(CC) $(CFLAGS) -c $< -o $@
$(OBJDIR)/%.o : %.f
	$(FC) $(FFLAGS) -c $< -o $@
$(OBJDIR)/%.o : adapter/%.c
	$(CC) $(CFLAGS) -c $< -o $@
$(OBJDIR)/%.o : adapter/%.cpp
	$(CXX) $(CFLAGS) -c $< -o $@

# Source files in the $(CCX) folder
$(OBJDIR)/%.o : $(CCX)/%.c
	$(CC) $(CFLAGS) -c $< -o $@
$(OBJDIR)/%.o : $(CCX)/%.f
	$(FC) $(FFLAGS) -c $< -o $@

# Generate list of object files from the source files, prepend $(OBJDIR)
OCCXF = $(SCCXF:%.f=$(OBJDIR)/%.o)
OCCXC = $(SCCXC:%.c=$(OBJDIR)/%.o)
OCCXMAIN = $(SCCXMAIN:%.c=$(OBJDIR)/%.o)
OCCXC += $(OBJDIR)/ConfigReader.o

$(OBJDIR)/ccx_preCICE: $(OBJDIR) $(OCCXMAIN) $(OBJDIR)/ccx_2.13.a
	$(FC) -fopenmp -Wall -O3 -o $@ $(OCCXMAIN) $(OBJDIR)/ccx_2.13.a $(LIBS)

$(OBJDIR)/ccx_2.13.a: $(OCCXF) $(OCCXC)
	ar vr $@ $?

$(OBJDIR):
	mkdir -p $(OBJDIR)

clean:
	rm -f $(OBJDIR)/*.o $(OBJDIR)/ccx_2.13.a $(OBJDIR)/ccx_preCICE
```

* CalculiX and results for Paraview:
CalculiX Extras written by [Peter A. Gustafson](https://www.openaircraft.com/calculix-extras/), it extends CalculiX to write results into [ExodusII](https://gsjaardema.github.io/seacas/) format (.exo). Postprocessing can be accomplished with several readers. A recommended postprocessor is [Paraview](https://www.paraview.org/).

