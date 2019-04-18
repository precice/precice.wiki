# Building with CMake

## Build

Building preCIC on CoolMUC is similar building it on other supercomputers. If you load modules for any preCICE related installation, make sure the used mpi versions are consistent. This is also relevant for any solver you want to couple with preCICE. Therefore, it might be helpful to have a look in your solvers module installation before you start compiling preCICE. You can use `module show` to get information about specific modules.

### Basic building (without PETSc or Python)

Most of the necessary dependencies for a basic building are available via modules. We make here exemplary usage of `mpi.intel/2018_gcc` for the mpi dependency, since we load later on an OpenFOAM module, which needs this mpi version:
```
module load gcc/7
module load mpi.intel/2018_gcc
module load boost/1.68.0
module load cmake/3.12.1
```
Steps for the Eigen dependency are describes in the [SuperMUC wiki](https://github.com/precice/precice/wiki/SuperMUC). Afterwards, follow the usual building instructions for CMake and run:
```
mkdir build && cd build
cmake -DBUILD_SHARED_LIBS=ON -DPETSC=OFF -DPYTHON=OFF -DCMAKE_INSTALL_PREFIX=/path/to/precice/installation -DCMAKE_BUILD_TYPE=RelWithDebInfo ..
make -j 12
make install
```

If you want to install a solver/adapter, which has **yaml-cpp** as dependency (e.g. OpenFOAM-adapter or CalculiX-adapter), its compilation will probably lead to linking errors for yaml-cpp versions yaml-cpp >= 0.6. Since a yaml-cpp < 0.6 requires boost < 1.67 and preCICE needs at least a boost version >= 1.65.1, we need to compile our own boost. Therefore, download the desired (in your case 1.65.1) boost version from the [boost version history](https://www.boost.org/users/history/) and copy it to CoolMUC.
```
tar -xzvf boost_1_65_1.tar.gz
cd boost_1_65_1
./bootstrap.sh --with-libraries=log,thread,system,filesystem,program_options,test --prefix=/path/to/installation/target
./b2 install
```
This installs boost in your prefix directory. You need to add the `prefix/lib` path to your `LD_LIBRARY_PATH` and your `prefix/include` path to your `CPLUS_INCLUDE_PATH`. Additionally, set the `BOOST_ROOT` according to your 
prefix. If your prefix is `$SCRATCH/local`, the result might look like:
```
export LD_LIBRARY_PATH="$SCRATCH/local/lib:${LD_LIBRARY_PATH}"
export CPLUS_INCLUDE_PATH="$SCRATCH/local/include:${CPLUS_INCLUDE_PATH}"
export BOOST_ROOT='/gpfs/scratch/pr63so/ge29liv3/local'`
```
Then, follow the description above (without loading the boost module).

If you have finished your installation, make sure you add your preCICE installation path to your `PKG_CONFIG_PATH`, so that other programs find it:
```
export PKG_CONFIG_PATH="/my/precice/install/prefix/lib/pkgconfig"
```

### PETSc

There are some available versions of PETSc. You might want to pick one of them and install preCICE. In our case, the available versions are unfortunately not compatible with our (above) chosen mpi version and the compilation fails. Hence, we install our own PETSc version: 
```
git clone -b maint https://bitbucket.org/petsc/petsc petsc
```
PETSc depends on BLAS and LAPACK. You could either download the LAPACK tar ball, which includes also BLAS from their [webpage](http://www.netlib.org/lapack/) or you let PETSc download and compile it automatically, which is shown below.

The PETSc `configure` script will fail on the login nodes, (probably) since mpi is disabled. Hence, you need to start an interactive job, before you run the script. Details on how to do this can be found on the [lrz webpage](https://doku.lrz.de/display/PUBLIC/Running+parallel+jobs+on+the+Linux-Cluster)

If you use lxlogin5, you could do
```
salloc --ntasks=12
```
As mentioned above, we want to use `mpi.intel/2018_gcc`. You may get an error message, if you run the configure script without specifying the `mpi-dir`. If you use another version, you can look it up with `module show` under `I_MPI_ROOT`. Then, run the configure script and follow the instructions:
```
./configure --with-mpi-dir=/lrz/sys/intel/studio2018_p4/impi/2018.4.274 --download-fblaslapack=1
```
You may additionally specify a `--prefix` for the target directory. Then, you just need to set `PETSC_DIR= prefix`.
If you don't specify it, you need to set `PETSC_DIR=/path/to/petsc` and `PETSC_ARCH`. Additionally, export your paths:
```
export LD_LIBRARY_PATH=$PETSC_DIR/$PETSC_ARCH/lib:$LD_LIBRARY_PATH
export CPATH=$PETSC_DIR/include:$PETSC_DIR/$PETSC_ARCH/include:$CPATH
export LIBRARY_PATH=$PETSC_DIR/$PETSC_ARCH/lib:$LIBRARY_PATH
export PYTHONPATH=$PETSC_DIR/$PETSC_ARCH/lib
```
Afterwards, you could follow the usual building instructions: 
```
mkdir build && cd build
CC=mpicc CXX=mpicxx cmake -DPETSC=ON -DPYTHON=OFF -DCMAKE_INSTALL_PREFIX=/path/to/precice/installation -DCMAKE_BUILD_TYPE=Release ../..
make -j 12
make install
```

## Run tests
Since the preCICE tests also need mpi, you need to start an interactive job as described above:
```
salloc --ntasks=12
cd $SCRATCH/precice/build
ctest
```
Don't forget to source your paths and modules, if you don't specify them in your `.bashrc`.

Another option is the usage of a jobscript. An exemplary script might look like this:
```
#!/bin/bash
#SBATCH -o $SCRATCH/clusteroutput.out 
#SBATCH -D $SCRATCH
#SBATCH -J precice_tests 
#SBATCH --get-user-env 
#SBATCH --clusters=mpp2
#SBATCH --ntasks=28 
#SBATCH --mail-type=end 
#SBATCH --mail-user=examplemail@domain.de 
#SBATCH --export=NONE 
#SBATCH --time=08:00:00 
source /etc/profile.d/modules.sh
cd $SCRATCH/
source modules.txt
cd $SCRATCH/precice/build
ctest
```

More information are on the [lrz webpage](https://doku.lrz.de/display/PUBLIC/Running+parallel+jobs+on+the+Linux-Cluster). Start the job with `sbatch name_of_jobscript.job`.

# Notes on OpenFOAM

There are several OpenFOAM versions available. A full can be found in the directory `/lrz/sys/applications/OpenFOAM`. In order to load one specific version, source the `bashrc` file. In this example, we make use of OpenFOAM -v1812+.impi.gcc. This corresponds to our used mpi version `mpi.intel/2018_gcc`. To source the OpenFOAM environment, run:
```
source /lrz/sys/applications/OpenFOAM/OpenFOAM-v1812+.impi.gcc/OpenFOAM-v1812/etc/bashrc_impi.gcc_dbg
```

For the Openfoam-adapter, yaml-cpp is needed. As mentioned above, you probably get linking errors for yaml-cpp >= 0.6. Hence, we [download version 0.5.2](https://github.com/jbeder/yaml-cpp/archive/release-0.5.3.tar.gz) and copy it to CoolMUC. Then, run
```
tar -xzvf yaml-cpp-yaml-cpp-0.5.3.tar.gz
cd yaml-cpp-yaml-cpp-0.5.3
mkdir build && cd build
cmake -DBUILD_SHARED_LIBS=ON -DCMAKE_INSTALL_PREFIX=path/to/install/target ..
make -j 12
make install
```
You need to add the target to your `LD_LIBRARY_PATH`. Afterwards, compile the adapter as described in the [building instructions](https://github.com/precice/openfoam-adapter/wiki/Building).