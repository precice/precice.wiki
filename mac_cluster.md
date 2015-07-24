### General Information
* [MAC-Cluster](http://www.mac.tum.de/wiki/index.php/MAC_Cluster)
* allocate interactive shell: `salloc --partition=snb --ntasks=1 --cpus-per-task=32`
* run in interactive shell: e.g. `mpiexec.hydra -ppn 1 -n 1 ./executable parameters ...`
* each node has 16 physical resp. 32 virtual cores. this means, the following combinations should be made for scale-up tests (to always reserve full nodes): (salloc ntasks, salloc cpus-per-task, mpiexec ppn, mpiexec n): (1,32,1,1), (2,16,2,2), (4,8,4,4), (8,4,8,8), (16,2,16,16), (32,2,16,32), (64,2,16,64), ...

### Building ###
* exactly the same as on [SuperMUC] (SuperMUC)

### Run
* i always run the 2 solvers and the 2 servers (binprecice) on different nodes, so e.g. 4 shells, 4 sallocs.

