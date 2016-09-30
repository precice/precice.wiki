# Building on Hazel Hen

## Modules
```
module swap PrgEnv-cray PrgEnv-gnu
module load tools/scons
module load tools/python/2.7.8
module load tools/boost
```
## Other dependencies
Install Eigen and set the variables as described in [Building](Building)

## Compilation
You **must** use ```platform=hazelhen``` for compilation.
```
scons petsc=off python=off compiler=CC platform=hazelhen
```