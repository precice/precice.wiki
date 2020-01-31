:warning: This page needs updates for preCICE v2 :warning:

:information_source: The MAC Cluster was shut down in 2018. However, these instructions may also be useful for users of other HPC systems.

## General Information
Read first some information about the [MAC-Cluster](http://www.mac.tum.de/wiki/index.php/MAC_Cluster) and about [Running parallel jobs with SLURM](https://www.lrz.de/services/compute/linux-cluster/batch_parallel/).

You may allocate an interactive shell like this: 

```salloc --partition=snb --ntasks=1 --cpus-per-task=32```

Then you can run your executable in the interactive shell: e.g. 

```mpiexec.hydra -ppn 1 -n 1 ./executable parameters ...```

Note that each node has 16 physical resp. 32 virtual cores. This means that the following combinations should be applied for scaling tests (to always reserve full nodes): (salloc ntasks, salloc cpus-per-task, mpiexec ppn, mpiexec n): (1,32,1,1), (2,16,2,2), (4,8,4,4), (8,4,8,8), (16,2,16,16), (32,2,16,32), (64,2,16,64), ...

## Building preCICE
To build preCICE on the MAC Cluster you may follow the same [instructions for building for SuperMUC](SuperMUC).
In SCons you need to set `platform=supermuc` also in the case of the MAC Cluster. Note that, in contrast to SuperMUC, you can access GitHub from the MAC Cluster.

You should build preCICE on the login node of the MAC Cluster partition that you are going to use.

## Running the tests
In order to run the tests, [the same instructions as for SuperMUC](SuperMUC) apply. After you load the correct modules, you may execute the tests in a compute node, from your `PRECICE_ROOT` directory:

```
salloc --partition=snb --ntasks=1 --cpus-per-task=32
srun ./tools/compileAndTest.py -t
exit
```

**Note:** Before preCICE v1.1.0, the `-t` option was named `-b`.
