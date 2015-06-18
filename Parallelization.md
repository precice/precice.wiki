This page documents the status quo of the parallelization of preCICE.

### Algorithmic Level, Big Picture ###
* solver process with rank 0 runs in `master_mode`, all others in `slave_mode` 
* data and meshes are distributed on slaves
* mapping and post processing are computed on distributed data

### Changes to the Config ###
* server tag is substituted by master tag in case you want to use the master-based approach.
* server approach is also still possible
* example:

```xml                 
    <participant name="NASTIN">
      <master:mpi-single/>
      <use-mesh name="NASTIN_Mesh" provide="yes"/>
      <use-mesh name="SOLIDZ_Mesh" from="SOLIDZ"/>
    </participant>
```

### Gather/Scatter Meshes ###
* during `initialize()`, received meshes are scattered (`scatterMesh()`) and meshes to sent are gathered (`gatherMesh`). Both happens in `CommunicatedGeometry.specializedCreate()`
* to store the distribution every `Mesh` (only the master) holds a `std::map<int,std::vector<int> > _vertexDistribution` mapping each rank to all vertexIDs that this rank holds
* the scattering works in two filtering steps. First, the mesh is filtered at the master individually for each slave, according to a bounding box. Second, each slave filters the remaining bounding box by a preliminary mapping.
 
### Master-Slave Communication ###
* is handled in `utils/MasterSlaveCommunication.hpp` (static)

### Global Communication ###
* is handled in the new package `m2n`
* two possibilities are implemented: a `GatherScatterCommunication` and a true `PointToPointCommunication`
* the latter is the default scheme and excludes `file` as well as `mpi-single` communication
* an example for the config (old ```communication``` tag is not supported any longer):

```xml
<m2n:mpi from="NASTIN" to="SOLIDZ" exchange-directory="../"/>
```

### Non-supported Features (Error messages should appear) ###
* mapping combinations read-conservative and write-consistent
* RBF mapping 
* restart mode, exports, checkpointing
* quasi-Newton coupling methods
* balance vertex position action
* MultiCouplingScheme (still need to test this)
* built-in as well as loaded geometries
* geometry-mode might not be 100% functional 
* geometry offsets

### Comparison of Results to the Server Approach ###
* many features will give binary identical results, including the communication itself
* computations, however, might differ as dot-products are now based on a different summation order
* also the receiving of a mesh might lead to the duplication of nodes, which are then accounted twice. Please not, that this is not the case for provided meshes

