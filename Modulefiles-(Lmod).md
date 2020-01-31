:warning: This page needs updates for preCICE v2 :warning:

# Writing module files for `preCICE` (Lmod)

There are good reasons than one wants to keep several variants of `preCICE` available. Examples would be different `preCICE` versions or `preCICE` compiled with different compile options. One way to achieve this is to use an environment module system such as `Lmod`, see [https://lmod.readthedocs.io](https://lmod.readthedocs.io). 

## Preliminaries

- `Lmod` is installed and configured. How to do this can be found on the project homepage [https://lmod.readthedocs.io](https://lmod.readthedocs.io). The environment variable `MODULEPATH` is set.
- `preCICE` is installed on the system.
- Ubuntu 18.04 is used and the dependencies for `preCICE` (`libxml`, `boost`, `PETSc`, `Eigen`) are installed through the package manager `apt`. 
- We keep the examples minimal. It would be good to provide more information in the `help` and `whatis` fields.
- Names used are suggestions and should be adapted depending on version numbers, compile options and so on.

## The module files

Three module files are used since one has to set environment variables for three libraries:
1. `Eigen`
1. `PETSc`
1. `preCICE`

### Module file for `Eigen`

A directory `Eigen` is created in one of the directories contained in `MODULEPATH`. The module file is saved inside this directory, is called `3-Ubuntu.lua` and has the following content:

```lua
help([[
Eigen is a C++ template library for linear algebra: matrices, vectors, numerical solvers, and related algorithms.

Version: 3 (Ubuntu)
]])

whatis("Eigen is a C++ template library for linear algebra: matrices, vectors, numerical solvers, and related algorithms.")
whatis("Version: 3 (Ubuntu)")

prepend_path( "CPLUS_INCLUDE_PATH", "/usr/include/eigen3" )
```

### Module file for `PETSc`

A directory `PETSc` is created in one of the directories contained in `MODULEPATH`. The module file is saved inside this directory, is called `3.7.7-Ubuntu.lua` and has the following content:

```lua
help([[
PETSc, pronounced PET-see (the S is silent), is a suite of data structures and routines for the scalable (parallel) solution of scientific applications modeled by partial differential equations.

Version: 3.7.7 installed from Ubuntu repository via apt

URL: https://www.mcs.anl.gov/petsc/
]])

whatis("Version: 3.7.7 installed from Ubuntu repository via apt")
whatis("Keywords: Solver, Library")
whatis( "URL: https://www.mcs.anl.gov/petsc/" )
whatis("Description: Numerical library for sparse linear algebra")

local base = "/usr/lib/petscdir/3.7.7"
local arch = "x86_64-linux-gnu-real"
local petsc_full_dir = pathJoin( base, arch )

setenv(       "PETSC_DIR", base )
setenv(       "PETSC_ARCH", arch )
prepend_path( "LD_LIBRARY_PATH", pathJoin( petsc_full_dir,"lib" ) )
prepend_path( "CPATH", pathJoin( petsc_full_dir, "include" ) )
prepend_path( "LIBRARY_PATH", pathJoin( petsc_full_dir, "lib" ) )
prepend_path( "PYTHONPATH", pathJoin( petsc_full_dir, "lib" ) )
```

### Module file for `preCICE`

This module file assumes that `preCICE` was installed using SCons. If `preCICE` is compiled using `CMake`, the module file has to be adapted accordingly as `CMake` creates a different directory structure. 

A directory `preCICE` is created in one of the directories contained in `MODULEPATH`. The module file is saved inside this directory, is called `1.3-Debug-PETSc-Python.lua` and has the following content:

```lua
help([[
preCICE (Precise Code Interaction Coupling Environment) is a coupling library for partitioned multi-physics simulations, including, but not restricted to fluid-structure interaction and conjugate heat transfer simulations. 
]])


whatis("preCICE (Precise Code Interaction Coupling Environment) is a coupling library for partitioned multi-physics simulations, including, but not restricted to fluid-structure interaction and conjugate heat transfer simulations. ")
whatis("Version: 1.3")
whatis("Keywords: Coupling, Library")
whatis("URL: https://github.com/precice/precice/wiki")
whatis("Description: Parallel, coupling library")

if (not isloaded("Eigen/3-Ubuntu")) then
  load( "Eigen/3-Ubuntu" )
end

if (not isloaded("PETSc/3.7.7-Ubuntu")) then
  load( "PETSc/3.7.7-Ubuntu" )
end

local base = "/home/USERNAME/software/precice/precice-1.3.0/"
local build = pathJoin(base,"build")
local lib = pathJoin(build,"debug")

setenv(       "PRECICE_ROOT", base )
prepend_path( "LD_LIBRARY_PATH", lib )

```
The modules checks if the previously defined modules for the dependencies `Eigen` and `PETSc` are loaded. If this is not the case, the module file will load them.

**Important**
The command `local base = "/home/USERNAME/software/precice/precice-1.3.0/"` has to point to the path where `preCICE` is installed. You have to change this line according to your settings!



