## Build

See also the [general build instructions](Building).

* To be put in your .bashrc: 

```
module load boost/1.58_gcc
export LIBRARY_PATH=$LIBRARY_PATH:$BOOST_LIBDIR
export CPLUS_INCLUDE_PATH=$CPLUS_INCLUDE_PATH:$BOOST_INCDIR

module load python
module load scons
module unload mpi.ibm
# module unload mkl # Probably not needed to unload anymore
module load mpi.intel
module load gcc/4.8  # This is needed even if you use the icc to switch the icc into gcc 4.8.1 compatibility mode
```
* `mkdir software; cd software; mkdir src; cd src`
* copy precice here (you cannot reach gitlab from supermuc)
* `cd precice`
* `scons python=off compiler=mpicxx build=release platform=supermuc`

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

## Standard Session

--------------------------------------------------------------------------------

Synthesizing the two guides, [Multi-Hop SSH and SCP](multi-hop-ssh-and-scp) and [Git Behind a Restrictive Firewall](git-behind-a-restrictive-firewall), the standard session to work with preCICE on SuperMUC would look as follows:

```shell
ssh -N -L 54321:supermuc.lrz.de:22 user@atsccs30.informatik.tu-muenchen.de
```

```shell
ssh -p 54321 -R 12345:vmbungartz6.informatik.tu-muenchen.de:22 di73fix@localhost
```

```shell
module load git
```

```shell
git clone ssh://git@localhost:12345/gatzhamm/precice.git
```