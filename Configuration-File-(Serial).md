The configuration file, as the name suggests, enables you to alter your program's behavior to a deep level of detail. This guide explains the significance of its content with reference to the serial 1D case [`precice-config.xml`](https://github.com/precice/elastictube1d/blob/master/ConfigurationFiles/precice-config.xml).
You can always generate a complete reference for all allowed options by
```
./binprecice xml 100 > manual.xml
```
where `100` is the desired line length in the output file `manual.xml`. A copy of this can be found in the [XML Reference](https://github.com/precice/precice/wiki/XML-Reference) page.

Let's dive into the file and discuss the individual options.

***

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
preCICE does not fully support 1D solvers. For this example, however, we can treat our 1D solvers as 2D solvers by ignoring all the y-components.  

***

```xml
<data:scalar name="Stresses"/> 
<data:scalar name="Displacements"/>
```

Here, scalar datasets are defined, which are later assigned to the meshes used in the simulation. 
* `name`: Unique name for the dataset.

Please note that throughout the tutorial, the more general coupling field `Stresses` and `Displacements` are used. The actual code uses the specific field `Pressure` and `CrossSectionLength` instead.

If required a vector field can be specified in a similar manner. The format is as follows: 

```xml
<data:vector name="{string}"/>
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

These lines specify a surface mesh consisting of vertices and, optionally, edges and triangles (they are needed in special circumstances, for example when a nearest projection mapping is used). The vertices carry data, specified in the `use-data` tag. The geometry data of the mesh can either be provided by a participant (see tag `use-mesh`) or by the `geometry` tag (not used here).
* `mesh name`: Specifies a unique name for the mesh.
* `use-data name`: Specifies a previously-defined dataset that is assigned to this mesh.

***

```xml
<participant name="FLUID"> 
    <use-mesh name="Fluid_Nodes" provide="yes"/> 
    <use-mesh name="Structure_Nodes" from="STRUCTURE"/> 

    <write-data name="Stresses" mesh="Fluid_Nodes"/> 
    <read-data name="Displacements" mesh="Fluid_Nodes"/> 

    <mapping:nearest-neighbor direction="write" from="Fluid_Nodes" to="Structure_Nodes" constraint="consistent" timing="initial"/> 
    <mapping:nearest-neighbor direction="read"  from="Structure_Nodes" to="Fluid_Nodes" constraint="consistent" timing="initial"/> 

    <!-- Optional - Not included in the provided configuration file. -->
    <export:vtk timestep-interval="10" directory="output/"/> 
</participant>

<participant name="STRUCTURE"> 
    <use-mesh name="Structure_Nodes" provide="yes"/> 

    <write-data name="Displacements" mesh="Structure_Nodes"/> 
    <read-data name="Stresses" mesh="Structure_Nodes"/> 

    <!-- Optional - Not included in the provided configuration file. -->
    <export:vtk timestep-interval="10" directory="output/"/> 
</participant>
```

Here we specify the behavior of both coupled solvers `FLUID` and `STRUCTURE` (in preCICE nomenclature: participants). `FLUID` uses two meshes: it defines / provides its own mesh `Fluid_Nodes` (see `fluid_solver.cpp`) and accepts `Structure_Nodes` from participant `STRUCTURE`.
* `participant name`: Name of participant whose behavior we wish to specify.
* `use-mesh name`: Name of mesh that will be used by this participant.
* `provide`: Does this participant provide the mesh in its implementation? 
* `from`: If the mesh is provided by another participant, specify the name here.

We know that the participant `FLUID` writes to the preCICE interface dataset `Stresses`. `FLUID` needs to read from the preCICE interface dataset `Displacements`. However, since the `Displacements` is provided by the participant `STRUCTURE` on the mesh `Structure_Nodes`, we need to map it to the mesh `Fluid_Nodes`. Similarly, since the participant `STRUCTURE` reads the dataset `Stresses` from the mesh `Structure_Nodes`, we need to map it from the `Fluid_Nodes` to the `Structure_Nodes`.
The mapping is done in a nearest neighbor manner `mapping:nearest-neighbor`.
* `write-data name`: Name of a previously-defined dataset that needs to be written.
* `read-data name`: Name of a previously-defined dataset that needs to be read.
* `mesh`: Name of mesh to / from which data needs to be written / read respectively.
* `direction`: Specify the direction of mapping. Can be `write` or `read`.
* `from`: Name of source mesh.
* `to`: Name of destination mesh.
* `constraint`: Mapping restriction. Can be either consistent or conservative. Read more about this in the [Changes for Parallel Solvers](https://github.com/precice/precice/wiki/Changes-for-Parallel-Solvers).
* `timing`: Timing of the mapping, i.e. when the mapping is computed. Can be `initial` (computed only once), `onadvance`, or `ondemand` (re-computed multiple times in case of changing coupling meshes).

The `export:vtk` tag specifies that the output must be written in vtk format.
* `timestep-interval`: Timestep-interval in which data should be written.
* `directory`: Directory in which the output should be written (it must already exist).

This tag is optional. In practice the output is usually handled and configured separately by each participant, although this option remains available.

***

```xml
<m2n:sockets from="FLUID" to="STRUCTURE" distribution-type="gather-scatter" network="lo"/>
```

The participants need a way to communicate with one another. preCICE provides different options for communication (see the [XML reference](https://github.com/precice/precice/wiki/XML-Reference)). Here, we use TCP/IP socket communication.
* `from`: Name of the first participant involved in communication. This is the one that initiates communication. For the most of the cases, it makes no difference which participant initiates the communication. 
* `to`: Name of the second participant involved in communication.
* `network`: This option specifies the network over which communication must occur, and is by default set to `lo` to indicate the local network. **Note**: Change this to `ib0` when working on the [SuperMUC](https://github.com/precice/precice/wiki/SuperMUC) (or other clusters) to specify the infiniband network.
* `distribution-type`: Please set this option to `gather-scatter` if at least one participant runs in serial. If both participants run in parallel, communication is more efficient if you set the option to `point-to-point`.   

***

```xml
<coupling-scheme:serial-implicit> 
    <participants first="FLUID" second="STRUCTURE"/> 

    <max-time value="1.0"/> 
    <timestep-length value="1e-2"/> 
    <max-iterations value="40"/> 

    <exchange data="Stresses" mesh="Structure_Nodes" from="FLUID" to="STRUCTURE"/> 
    <exchange data="Displacements" mesh="Structure_Nodes" from="STRUCTURE" to="FLUID" initialize="true"/> 

    <relative-convergence-measure data="Stresses" mesh="Structure_Nodes" limit="1e-5"/> 
    <relative-convergence-measure data="Displacements" mesh="Structure_Nodes" limit="1e-5"/> 

    <post-processing:IQN-ILS>
        <data name="CrossSectionLength" mesh="Structure_Nodes"/>
        <initial-relaxation value="0.01"/>
        <max-used-iterations value="50"/>
        <timesteps-reused value="8"/>
        <filter type="QR2" limit="1e-3"/>
    </post-processing:IQN-ILS>

    <extrapolation-order value="2"/> 
</coupling-scheme:serial-implicit>
```

Here we define the way the two participants are coupled with each other. We use a `serial-implicit` coupling scheme. `serial` refers to the fact that the two solvers operate serially with respect to each other - one waits for the other to finish its timestep. A `parallel` coupling-scheme would allow simultaneous computation of both solvers. `implicit`
means that we sub-iterate between both solvers in every timestep until convergence. An `explicit` scheme would let every solver only compute once and then already move on to the next timestep. 

* `first`: Name of the first participant (the one who leads the coupling).
* `second`: Name of the second participant (the post-processing at the convergence measures are applied at the second participant).
* `max-time value`: Total simulation runtime.
* `timestep-length value`: Length of the maximum allowed coupling timestep.
* `max-iterations value`: Maximum number of implicit sub-iterations.

Recall that, in the participant `FLUID`, we had mapped `Displacements` from and `Stresses` to the  mesh `Structure_Nodes`. Therefore, we need to exchange data through this mesh between the two participants. 
Please note that both participants must use this mesh with `use-mesh`.
Each dataset must be exchanged in the correct direction.
* `data`: Dataset to be exchanged.
* `mesh`: Name of the mesh through which data is exchanged.
* `from`: Source participant.
* `to`: Destination participant.
* `initialize`: Decided whether the coupling data should be already exchanged in the initialization (from the second to the first participant for serial coupling). This is necessary for the `Displacements` here as their referential position is at 1.0 (not at 0.0). Defaults to `false`. 

We further set convergence measures for the data sets, after which the implicit sub-iterations will be stopped. Different options are possible - here we use the `relative-convergence-measure`. 
* `data`: Dataset to be measured.
* `mesh`: Mesh holding the dataset data.
* `limit`: Convergence limit.
_Relative convergence measure_ simply means that convergence is achieved if `|data - oldData|< limit * |data|`, where all norms are L2 norms. The expression on the right-hand side is referred to as `relative limit` in the preCICE logging output.

The `extrapolation-order value` specifies the number of previous timesteps from which the initial guess for the next timestep is constructed. For example, if `value` is 2, then a second-order extrapolation of the next timestep's initial guess is done from the current and the previous timestep results.

preCICE offers various methods for post-processing. Here, we use the `IQN-ILS` scheme. For details on the method, please refer to the relevant literature, e.g. [here](https://www5.in.tum.de/pub/Lindner2015_MVQN.pdf).
* `data name`: Name of dataset to be post-processed.
* `mesh`: Mesh on which data is located.
* `initial-relaxation value`: value for first underrelaxation. 0.01 is a robust choice. 
* `max-used-iterations`: maximum number of columns in the quasi-Newton system. 50 is a robust choice.
* `timesteps-reused`: maximum number of reused timesteps in the quasi-Newton system. 8 is a good trade-off between efficiency and robustness. 
* `filter`: numerical scheme to filter out linear dependent columns in the quasi-Newton system. For more information, please refer to the [literature (Filtering)](http://www.sciencedirect.com/science/article/pii/S004579491630164X).

***

