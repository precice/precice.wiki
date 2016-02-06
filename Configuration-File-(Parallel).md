The configuration file, as seen already in the serial version, enables you to alter your program's behavior to a deep level of detail. This guide explains the significance of its content with reference to the parallel 1D case [`precice-config-parallel.xml`](https://github.com/precice/elastictube1d/blob/master/ConfigurationFiles/precice-config-parallel.xml).

```xml
<participant name="FLUID"> 
    <master:mpi-single>
    <use-mesh name="Fluid_Nodes" provide="yes"/> 
    <use-mesh name="Structure_Nodes" provide="STRUCTURE"/> 

    <write-data name="pressure" mesh="Fluid_Nodes"/> 
    <read-data name="displacement" mesh="Fluid_Nodes"/> 

    <mapping:nearest-projection direction="write" from="Fluid_Nodes" to="Structure_Nodes" constraint="conservative" timing="initial"/> 
    <mapping:nearest-projection direction="read"  from="Structure_Nodes" to="Fluid_Nodes" constraint="consistent" timing="initial"/> 

</participant>

<participant name="STRUCTURE"> 
    <master:mpi-single>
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

In this case, we use the `master` tag with `mpi-single` communication.

**Note that this is the only real change needed in the configuration file to switch from serial to parallel.**

***