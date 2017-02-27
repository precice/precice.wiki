The configuration file, as the name suggests, enables you to alter your program's behavior to a deep level of detail. This guide explains the significance of its content with reference to the serial 1D case [`precice-config.xml`](https://github.com/precice/elastictube1d/blob/master/ConfigurationFiles/precice-config.xml).

```xml
<precice-configuration>
</precice-configuration>
```

We open the scope of the configuration file. Please note that in this document, the indentation level is localized to each code snippet and is not maintained through the document.

***

```xml
<solver-interface dimensions="2">
</solver-interface>
```

This block specifies the scope in which details and features of the simulation are defined.
* `dimensions`: specifies the number of dimensions of the problem. Can be either 2 or 3.
preCICE does not fully support 1D solvers. For this example, however, we can treat our 1D solvers as 2D solvers by ignoring all y-components.  

***

```xml
<data:vector name="Stresses"/> 
<data:vector name="Displacements"/>
```

Here, vector datasets are defined, which are later assigned to the meshes used in the simulation. The number of components of each vector depends on the value of dimensions specified before.
* `name`: Unique name for the dataset.

Note that, if required a scalar field can be specified in a similar manner. The format is as follows: 

```xml
<data:scalar name="{string}"/>
```

***

```xml
<mesh name="Fluid_Nodes"> 
    <use-data name="Displacements"/> 
    <use-data name="Stresses"/> 
</mesh> 

<mesh name="Structure_Nodes"> 
    <use-data name="Displacements"/>   
    <use-data name="Stresses"/> 
</mesh>
```

These lines specify a surface mesh consisting of vertices and, optionally, edges and triangles (they are needed in special circumstances, for example when a nearest projection mapping is used). The vertices carry data, specified in the `use-data` tag. The geometry of the mesh can either be provided by a participant (see tag `use-mesh`) or by the `geometry` tag.
* `mesh name`: Specifies a unique name for the mesh
* `use-data name`: Specifies a previously-defined dataset that is assigned to this mesh.

***

```xml
<participant name="FLUID"> 
    <use-mesh name="Fluid_Nodes" provide="yes"/> 
    <use-mesh name="Structure_Nodes" from="STRUCTURE"/> 

    <write-data name="Stresses" mesh="Fluid_Nodes"/> 
    <read-data name="Displacements" mesh="Fluid_Nodes"/> 

    <mapping:nearest-projection direction="write" from="Fluid_Nodes" to="Structure_Nodes" constraint="consistent" timing="initial"/> 
    <mapping:nearest-projection direction="read"  from="Structure_Nodes" to="Fluid_Nodes" constraint="consistent" timing="initial"/> 

    <export:vtk timestep-interval="10" directory="output/"/> 
</participant>

<participant name="STRUCTURE"> 
    <use-mesh name="Structure_Nodes" provide="yes"/> 

    <write-data name="Displacements" mesh="Structure_Nodes"/> 
    <read-data name="Stresses" mesh="Structure_Nodes"/> 

    <export:vtk timestep-interval="10" directory="output/"/> 
</participant>
```

Here we specify the behavior of the participant `FLUID`. `FLUID` uses two meshes | it defines / provides its own mesh `Fluid_Nodes` (see `fluid_solver.cpp`) and accepts `Structure_Nodes` from participant `STRUCTURE`.
* `participant name`: Name of participant whose behavior we wish to specify.
* `use-mesh name`: Name of mesh that will be used by participant participant name.
* `provide`: Does the participant participant name provide mesh in its implementation? 
* `from`: If mesh is provided by another participant, specify the name here.

We know that the participant `FLUID` writes to the preCICE interface dataset `Stresses`. `FLUID` needs to read from the preCICE interface dataset Displacements. However, since `Displacements` is provided by participant `STRUCTURE` in mesh `Structure_Nodes`, we need to map it to the mesh `Fluid_Nodes`. Similarly, since participant `STRUCTURE` reads dataset `Stresses` from mesh `Structure_Nodes`, we need to map it from `Fluid_Nodes` to `Structure_Nodes`.
Mapping is done in a nearest projection manner `mapping:nearest-projection`.
* `write-data name`: Name of previously-defined dataset that needs to be written
* `read-data name`: Name of previously-defined dataset that needs to be read
* `mesh`: Name of mesh to / from which data needs to be written / read resp.
* `direction`: Specify direction of mapping. Can be write or read.
* `from`: Name of source mesh
* `to`: Name of destination mesh
* `constraint`: Mapping restriction. Can be either consistent or conservative. Read more about this in the [Configuration File (Parallel)](https://github.com/precice/precice/wiki/Configuration-File-(Parallel)).
* `timing`: Timing of the mapping. Can be initial, onadvance, or ondemand.

The `export:vtk` tag specifies that the output must be written in vtk format.
* `timestep-interval`: Timestep-interval in which data should be written.
* `directory`: Directory in which the output should be written.

***

```xml
<m2n:sockets from="FLUID" to="STRUCTURE" network="lo"/>
```

The participants need a way to communicate with one another. PreCICE provides a host of options for communication (see XML reference). Here, we use socket communication.
* `from`: Name of the first participant involved in communication. This is the one that initiates communication.
* `to`: Name of the second participant involved in communication.
* `network`: This option specifies the network over which communication must occur, and is by default set to `lo` to indicate the local network. **Note**: Change this to `ib0` when working on the SuperMUC to specify the infiniband network.

***

```xml
<coupling-scheme:serial-implicit> 
    <participants first="FLUID" second="STRUCTURE"/> 

    <max-time value="40.0"/> 
    <timestep-length value="1" valid-digits="8"/> 
    <max-iterations value="40"/> 

    <exchange data="Stresses" mesh="Structure_Nodes" from="FLUID" to="STRUCTURE"/> 
    <exchange data="Displacements" mesh="Structure_Nodes" from="STRUCTURE" to="FLUID" initialize="true"/> 

    <relative-convergence-measure data="Stresses" mesh="Structure_Nodes" limit="1e-5"/> 
    <relative-convergence-measure data="Displacements" mesh="Structure_Nodes" limit="1e-5"/> 

    <post-processing:aitken> 
        <data name="Displacements" mesh="Structure_Nodes"> 
        <initial-relaxation value="0.001"/> 
    </post-processing:aitken> 

    <extrapolation-order value="2"/> 
</coupling-scheme:serial-implicit>
```

Here we define the way the two participants are coupled with one another. We use a `serial-implicit` coupling scheme (preCICE provides several schemes to choose from). `serial` refers to the fact that the two solvers operate serially - one waits for the other to finish. `implicit` refers to implicit solution of equations by the solvers. The two participants are provided.
* `first`: Name of the first participant
* `second`: Name of the second participant
* `max-time value`: Total simulation runtime
* `timestep-length value`: Length of default timestep (recomputed in the simulation)
* `valid-digits`: Number of significant digits in timestep
* `max-iterations value`: Maximum number of implicit iterations

Recall, that in participant `FLUID`, we had mapped `Displacements` from and `Stresses` to the  mesh `Structure_Nodes`. Therefore, we need to exchange data through this mesh between the two participants. Each dataset must be exchanged in the correct direction.
* `data`: Dataset to be exchanged
* `mesh`: Name of mesh through which data is exchanged
* `from`: Source participant
* `to`: Destination participant
* `initialize`: |add description| (false (default) or true)

We can also set a convergence measure for the datasets, after which the implicit iterations will be stopped. This convergence measure can be defined in different ways (see XML reference) - here we use the `relative-convergence-measure`. The first participant is responsible for mapping.
* `data`: Dataset to be measured
* `mesh`: Mesh holding the dataset data
* `limit`: Convergence limit

PreCICE offers various methods for post-processing. Here, we use the `aitken` routine. Note that post-processing is done by the second participant.
* `data name`: Name of dataset to be post-processed
* `mesh`: Mesh on which data is located
* `initial-relaxation value`: |add description|

The `extrapolation-order value` specifies the number of previous timesteps from which the initial guess for the next timestep is constructed. For example, if `value` is 2, then a second-order extrapolation of the next timestep's initial guess is done from the current and the previous timestep results.

***

