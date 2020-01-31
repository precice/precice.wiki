:warning: This page needs updates for preCICE v2 :warning:

# Hazel Hen

## Building 

### Modules
```
module swap PrgEnv-cray PrgEnv-gnu
module load cray-python/3.6.1.1
module load cray-petsc # if distributed RBF are used.
module load tools/boost/1.66.0
```
### Other dependencies

#### Eigen
Install Eigen and set the variables as described in [Dependencies](https://github.com/precice/precice/wiki/Dependencies#eigen).

#### PETSc
Just load the module and use ```petsc=on``` for compilation: ```module load cray-petsc```

### Compilation
You **must** use ```platform=hazelhen``` for compilation.
```
scons petsc=on python=off compiler=CC platform=hazelhen
```

## Executing
### aprun
```aprun``` is used instead of ```mpirun```. However, you can execute only one ```aprun``` per node, i.e. for two aprun calls you must reserve at least two nodes.

### Network Interface
Use `ipogif0` for socket communication.