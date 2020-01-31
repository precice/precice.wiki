:warning: This page needs updates for preCICE v2 :warning:

### Build

See also the [general build instructions](Building).

* To be put in your .bashrc: 

```
module load python  #needed by scons
module unload intel
module load gcc/4.8.2
module switch openmpi impi
export PRECICE_BOOST_ROOT=$HOME/software/boost_1_53_0
```
* copy boost_1_53_0 to `software` (no installation needed!)
* copy `Eigen` to `src` (just as usual)
* `scons petsc=off python=off compiler=mpicxx build=release platform=supermuc -j32`

### ALYA
* you have to further `module load intel` (but only once preCICE is compiled)
* configure ALYA with `-L[PathToPreCICE]/build/last -lprecice -lstdc++ -lrt`
* for running: also put `module load intel` in your jobscript
* use `network="ib0"` for sockets communication beyond one node
 
