## Build

Building preCICE on SuperMUC or other LRZ systems is very similar to building it locally. The main differences are that we can easily get most of the dependencies through the module system and that we need to specify `platform=supermuc` in the scons.

You may build preCICE without PETSc or Python and still use most of its features.

### Basic building (without PETSc or Python)

See also the [general build instructions](Building).

* To be put in your .bashrc: 

```
module load boost/1.61_gcc
export LIBRARY_PATH=$LIBRARY_PATH:$BOOST_LIBDIR
export CPLUS_INCLUDE_PATH=$CPLUS_INCLUDE_PATH:$BOOST_INCDIR

module load python
module load scons
module unload mpi.ibm
# module unload mkl # Probably not needed to unload anymore
module load mpi.intel
module load gcc/4.8  # This is needed even if you use the icc to switch the icc into gcc 4.8.1 compatibility mode
module load binutils # This is needed to use a newer assembler. Without it, you may run into compatibility errors between the compiler and the assembler.
```
* get any other dependencies needed, which are not available through modules (e.g. Eigen).
* `mkdir software; cd software; mkdir src; cd src`
* copy precice here (you cannot reach gitlab from supermuc)
* `cd precice`
* `scons python=off petsc=off compiler=mpicxx build=release platform=supermuc`

When running a test case with a large number of cores on the $WORK disk you should use the scons option ```platform=supermuc``` in order to create `.address` files in separate folders instead of files.

### PETSc

* Use the petsc version provided from the LRZ: https://www.lrz.de/services/software/parallel/petsc/
* ```module load petsc/3.7```
* Compile as usual with petsc=on.

### Python
 * To be put in your .bashrc: 
```
export PRECICE_PYTHON_LIB_PATH=/lrz/sys/tools/python/2.7_anaconda_nompi/lib64
export PRECICE_PYTHON_INC_PATH=/lrz/sys/tools/python/2.7_anaconda_nompi/include/python2.7
export PRECICE_NUMPY_INC_PATH=/lrz/sys/tools/python/2.7_anaconda_nompi/lib64/python2.7/site-packages/numpy/core/include
```
* ... and I added the following in my job script. This is really hacky. If somebody comes up with a better solution let us know! (You cannot add this in your bash, since it conflicts with the module system. Furthermore, non of the modules does this for you) 
```
export LD_LIBRARY_PATH=$LD_LIBRARY_PATH:/lrz/sys/tools/python/2.7_anaconda_nompi/lib64
```
