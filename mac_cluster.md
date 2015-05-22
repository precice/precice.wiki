### General Information
* [MAC-Cluster](http://www.mac.tum.de/wiki/index.php/MAC_Cluster)
* allocate interactive shell: `salloc --partition=snb --ntasks=1 --cpus-per-task=32`
* run in interactive shell: e.g. `mpiexec.hydra -ppn 1 -n 1 ./executable parameters ...`
* each node has 16 physical resp. 32 virtual cores. this means, the following combinations should be made for scale-up tests (to always reserve full nodes): (salloc ntasks, salloc cpus-per-task, mpiexec ppn, mpiexec n): (1,32,1,1), (2,16,2,2), (4,8,4,4), (8,4,8,8), (16,2,16,16), (32,2,16,32), (64,2,16,64), ...

### Preparation
* copy boost to your home (e.g. boost_1_45_0) (no installation needed!)
* download/copy scons and install it. e.g. scons-1.2.0, check out the README file there
* add to pathes, e.g.: 
  * `export PATH=$PATH:~/software/bin/`
  * `export PYTHONPATH=~/software/lib64/scons-1.2.0/`
  * `export PRECICE_BOOST_ROOT=~/software/src/boost_1_45_0/`
* module load git
* clone precice from gitlab
* if necessary, copy t-arch to your precice/src folder
* to tackle the mpi-header-inclusion-order-problem, run once `python tools/python_scripts/insert_mpi_header.py` in the precice root. (don't commit this, don't develop on the cluster!)

### Compilation
* intel mpi is loaded by default: so just use: `scons python=off compiler=mpicc`
* to use with ateles, i loaded: 'module load gcc/4.7' and 'module load mpi.intel/4.1_gcc'

### Run
* i always run the 2 solvers and the 2 servers (binprecice) on different nodes, so e.g. 4 shells, 4 sallocs.

