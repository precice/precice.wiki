### modules and environment
```sh
module unload compilerwrappers
module load Boost/1.65.1-foss-2017b-Python-2.7.14 blas/netlib/gnu lapack/netlib/gnu eigen

export PETSC_DIR=
export PETSC_ARCH=arch-linux
export PRECICE_ROOT=
export LD_LIBRARY_PATH=$LD_LIBRARY_PATH:$SURFSARA_LIBRARY_PATH:$PETSC_DIR/$PETSC_ARCH/lib:$PRECICE_ROOT/build
export LIBRARY_PATH=$LIBRARY_PATH:$LD_LIBRARY_PATH
export CPATH=$CPATH:$SURFSARA_INCLUDE_PATH:$PRECICE_ROOT/src
```

Set `PETSC_DIR` and `PRECICE_ROOT` as locations where you want to build PETSc and preCICE, respectively.

### PETSc
The author built PETSc because available modules are built using intel compilers and the author didn't try those out.
Extract PETSc into `$PETSC_DIR` and from there,
```sh
./configure --with-shared-libraries
make all test
```

### cmake
`cmake` on cartesius is too old. Download, and from the extracted folder,
```sh
./bootstrap --prefix=$PWD
make
make install
export PATH=$PATH:$PWD/bin
```

### preCICE
From `$PRECICE_ROOT`,
```sh
mkdir build && cd build
cmake -DBUILD_SHARED_LIBS=ON -DCMAKE_BUILD_TYPE=Release -DEIGEN3_INCLUDE_DIR:String=$EIGEN3_ROOT/include/eigen3 ..
make
```

For linking other projects (and python module below), `libprecice.so` is in `$PRECICE_ROOT/build` and header files are in `$PRECICE_ROOT/src`. These variables are added to `LD_LIBRARY_PATH`, `LIBRARY_PATH`, and `CPATH` already in the first section.

For the python parts,
```sh
cd $PRECICE_ROOT/src/precice/bindings/python
python setup.py build
python setup.py install --user
```