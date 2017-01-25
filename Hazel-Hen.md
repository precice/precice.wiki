# Hazel Hen

## Building 

### Modules
```
module swap PrgEnv-cray PrgEnv-gnu
module load tools/scons
module load tools/python/2.7.8
module load tools/boost/1.60.0
```
### Other dependencies

#### Eigen
Install Eigen and set the variables as described in [Building](Building)

#### PETSc
Just load the module and use ```petsc=on``` for compilation: ```module load cray-petsc```

### Compilation
You **must** use ```platform=hazelhen``` for compilation.
```
scons petsc=off python=off compiler=CC platform=hazelhen
```

## Executing
### aprun
```aprun``` is used instead of ```mpirun```. However, you can execute only one ```aprun``` per node, i.e. for two aprun calls you must reserve at least two nodes.