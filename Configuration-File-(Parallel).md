The configuration file, as the name suggests, enables you to alter your program's behavior to a deep level of detail. This guide explains the significance of its content with reference to the parallel 1D case [`precice_config_for_1D_solvers_parallel.xml`](https://github.com/precice/Tube1D/blob/master/ConfigurationFiles/precice_config_for_parallel_1D_solvers_parallel).

```xml
<precice-configuration>
</precice-configuration>
```

Here, we take a look at what changes for a parallel code.

```xml
<participant name="FLUID"> 
    <master:mpi>
    <use-mesh name="Fluid_Nodes" provide="yes"/> 
    <use-mesh name="Structure_Nodes" provide="STRUCTURE"/> 

    <write-data name="pressure" mesh="Fluid_Nodes"/> 
    <read-data name="displacement" mesh="Fluid_Nodes"/> 

    <mapping:nearest-projection direction="write" from="Fluid_Nodes" to="Structure_Nodes" constraint="conservative" timing="initial"/> 
    <mapping:nearest-projection direction="read"  from="Structure_Nodes" to="Fluid_Nodes" constraint="consistent" timing="initial"/> 

</participant>

<participant name="STRUCTURE"> 
    <master:mpi>
    <use-mesh name="Structure_Nodes" provide="yes"/> 

    <write-data name="displacement" mesh="Structure_Nodes"/> 
    <read-data name="pressure" mesh="Structure_Nodes"/> 

</participant>
```

Here we specify the behavior of the participant `FLUID`. 

**Import for parallel solvers!** A solver in parallel has to use either a Master or a Server, but not both. If you use `master`, you do not have to start-up a further executable, all communication is handled peer to peer. One solver process becomes the  Master handling the synchronization of all slaves. With the `server` tag, it has to use preCICE in form of a separatly running server. Both `master` and `server` provide the following modes of communication:

* `mpi`: The communication between Master and slaves is done by mpi with startup in separated communication spaces.
* `mpi-single`: The communication between Master and slaves is done by mpi with startup in one communication spaces.
* `sockets`: The communication between Master and slaves is done by sockets.

In this case, we use the `master` tag with `mpi` communication.

`FLUID` uses two meshes | it defines / provides its own mesh `Fluid_Nodes` (see `fluid_solver.cpp`) and accepts `Structure_Nodes` from participant `STRUCTURE`.
* `participant name`: Name of participant whose behavior we wish to specify.
* `use-mesh name`: Name of mesh that will be used by participant participant name.
* `provide`: Does the participant participant name provide mesh in its implementation? 
* `from`: If mesh is provided by another participant, specify the name here.

We know that the participant `FLUID` writes to the preCICE interface dataset `pressure`. `FLUID` needs to read from the preCICE interface dataset `displacement`. However, since `displacement` is provided by participant `STRUCTURE` in mesh `Structure_Nodes`, we need to map it to the mesh `Fluid_Nodes`. Similarly, since participant `STRUCTURE` reads dataset `pressure` from mesh `Structure_Nodes`, we need to map it from `Fluid_Nodes` to `Structure_Nodes`.
Mapping is done in a nearest projection manner `mapping:nearest-projection`.
* `write-data name`: Name of previously-defined dataset that needs to be written
* `read-data name`: Name of previously-defined dataset that needs to be read
* `mesh`: Name of mesh to / from which data needs to be written / read resp.
* `direction`: Specify direction of mapping. Can be write or read.
* `from`: Name of source mesh
* `to`: Name of destination mesh
* `constraint`: |add description|. Can be either consistent or conservative.
* `timing`: |add description|. Can be initial, onadvance, or ondemand.

***