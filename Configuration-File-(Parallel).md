The configuration file, as seen already in the serial version, enables you to alter your program's behavior to a deep level of detail. This guide explains the significance of its content with reference to the parallel 1D case [`precice-config-parallel.xml`](https://github.com/precice/elastictube1d/blob/master/ConfigurationFiles/precice-config-parallel.xml).

```xml
<participant name="FLUID"> 
    <master:mpi-single>
    <use-mesh name="Fluid_Nodes" provide="yes"/> 
    <use-mesh name="Structure_Nodes" from="STRUCTURE"/> 

    <write-data name="pressure" mesh="Fluid_Nodes"/> 
    <read-data name="displacement" mesh="Fluid_Nodes"/> 

    <mapping:nearest-neighbor direction="read"  from="Structure_Nodes" to="Fluid_Nodes" constraint="consistent" timing="initial"/> 

</participant>

<participant name="STRUCTURE"> 
    <master:mpi-single>
    <use-mesh name="Structure_Nodes" provide="yes"/> 
    <use-mesh name="Fluid_Nodes" from="FLUID"/> 

    <write-data name="displacement" mesh="Structure_Nodes"/> 
    <read-data name="pressure" mesh="Structure_Nodes"/> 

    <mapping:nearest-neighbor direction="read" from="Fluid_Nodes" to="Structure_Nodes" constraint="consistent" timing="ondemand"/> 

</participant>


<!-- Communication method, use TCP sockets, Change network to "ib0" on SuperMUC -->
<m2n:sockets from="FLUID" to="STRUCTURE" network="lo"/>
```

Here we specify the behavior of the participant `FLUID`. 

**Important for parallel solvers!** A solver in parallel has to use either a Master or a Server, but not both. If you use `master`, you do not have to start-up a further executable, all communication is handled peer to peer. One solver process becomes the  Master handling the synchronization of all slaves. With the `server` tag, it has to use preCICE in form of a separatly running server. Both `master` and `server` provide the following modes of communication:

* `mpi`: The communication between Master and slaves is done by mpi with startup in separated communication spaces.
* `mpi-single`: The communication between Master and slaves is done by mpi with startup in one communication space.
* `sockets`: The communication between Master and slaves is done by sockets.

In this case, we use the `master` tag with `mpi-single` communication.

* `network`: This option specifies the network over which communication must occur, and is by default set to `lo` to indicate the local network. **Note**: Change this to `ib0` when working on the SuperMUC to specify the infiniband network.

**Mapping restrictions**: The variables used in this simulation are `pressure` and `crossSectionLength`. Both these quantities need to be mapped _consistently_. A short explanation follows:

_Conservative mapping_: When mapping between different grids (example, from a fine to a coarse grid, the value at a coarse node is computed as an aggregation of the corresponding fine nodes, such that the total force on the coarse and fine grid is the same. This is required for quantities that are absolute (e.g. Force, Mass, etc.). An example can be seen here:

```
     f=2    f=1    f=2    f=1    f=2
------+------+------+------+------+------
          \  |  /       \  |  /          
-------------+-------------+-------------
         f=(2+1+1)     f=(1+1+2)         
```

_Consistent mapping_: For quantities that are normalized (for example, pressure, which is force _per unit area_), we need a consistent mapping. This means that the value at coarse nodes is the same as the value at the corresponding fine node. See here for an example:

```
     p=2    p=1    p=2    p=1    p=2
------+------+------+------+------+------
             |             |             
-------------+-------------+-------------
            p=1           p=1            
```

preCICE's parallel version supports the consistent mapping only in a `read` sense, i.e. when reading from another solver's mesh. Thus: 
* We need to remove the `write` mapping from the `FLUID` solver, and change it to a `read` mapping in the `STRUCTURE` solver.
* We also need to provide the mesh `Fluid_Nodes` in `STRUCTURE`.
* Finally, the timing of the mapping should be `ondemand`.

**Note that this is the only real change needed in the configuration file to switch from serial to parallel.**

***