This new page with additional information on Mapping will become available soon. In the meantime, feel free to [contact us](https://www.precice.org/resources/#contact) for any questions!



The configuration file, as seen already in the serial version, enables you to alter your program's behavior to a deep level of detail. This guide explains the significance of its content with reference to the parallel [1D example](https://github.com/precice/precice/wiki/1D-Example), [precice-config-parallel.xml](https://github.com/precice/elastictube1d/blob/master/ConfigurationFiles/precice-config-parallel.xml).

```xml
<participant name="FLUID"> 
    <master:mpi-single>
    <use-mesh name="Fluid_Nodes" provide="yes"/> 
    <use-mesh name="Structure_Nodes" from="STRUCTURE"/> 

    <write-data name="Stresses" mesh="Fluid_Nodes"/> 
    <read-data name="Displacements" mesh="Fluid_Nodes"/> 

    <mapping:nearest-neighbor direction="read"  from="Structure_Nodes" to="Fluid_Nodes" constraint="consistent" timing="initial"/> 

</participant>

<participant name="STRUCTURE"> 
    <master:mpi-single>
    <use-mesh name="Structure_Nodes" provide="yes"/> 
    <use-mesh name="Fluid_Nodes" from="FLUID"/> 

    <write-data name="Displacements" mesh="Structure_Nodes"/> 
    <read-data name="Stresses" mesh="Structure_Nodes"/> 

    <mapping:nearest-neighbor direction="read" from="Fluid_Nodes" to="Structure_Nodes" constraint="consistent" timing="initial"/> 

</participant>


<!-- Communication method, use TCP sockets, Change network to "ib0" on SuperMUC -->
<m2n:sockets from="FLUID" to="STRUCTURE" network="lo"/>
```

Here we specify the behavior of the participant `FLUID`. 

**Important for parallel solvers** A solver in parallel has to use either a Master or a Server, but not both. If you use `master`, you do not have to start-up a further executable, all communication is handled peer to peer. One solver process becomes the  Master handling the synchronization of all slaves. With the `server` tag, you have to use `binprecice` as a separately running server. Both `master` and `server` provide the following modes of communication:

* `mpi`: The communication between Master and slaves is done by mpi with startup in separated communication spaces. (uses MPI Ports)
* `mpi-single`: The communication between Master and slaves is done by mpi with startup in one communication space.
* `sockets`: The communication between Master and slaves is done by TCP/IP sockets.

In this case, we use the `master` tag with `mpi-single` communication.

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
* The participant `STRUCTURE` needs to `use` the mesh `Fluid_Nodes` (in order to define the mapping).
* Data exchange of the `Stresses` must be executed over the mesh `Fluid_Nodes`. Therefore, we need to modify the coupling scheme for `exchange` and `relative-convergence-measure`:

```xml
<coupling-scheme:serial-implicit>
...
      <exchange data="Stresses"      mesh="Fluid_Nodes" from="FLUID" to="STRUCTURE" />
      <exchange data="Displacements" mesh="Structure_Nodes" from="STRUCTURE" to="FLUID" initialize="true"/>
      <relative-convergence-measure data="Stresses"        mesh="Fluid_Nodes" limit="1e-5"/>
      <relative-convergence-measure data="Displacements" mesh="Structure_Nodes" limit="1e-5"/>
...
</coupling-scheme:serial-implicit>
```

_Note:_ Similarly, preCICE's parallel version supports the conservative mapping only in a `write` sense, i.e. when writing to another solver's mesh. No changes are required here.

***

In the source code, you simply have to give the correct rank and size to preCICE. This is the only necessary change.

```cpp
MPI_Init(&argc, &argv);
MPI_Comm_rank(MPI_COMM_WORLD, &rank);
MPI_Comm_size(MPI_COMM_WORLD, &size);
std::string solverName = "FLUID";
SolverInterface interface(solverName, rank, size);
```

***

Read more details for the [parallelization of the fluid solver](Parallel-Solver-API-other-details) itself.