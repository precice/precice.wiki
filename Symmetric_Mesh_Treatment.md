### Abstract
This page describes the changes to the API and the config we introduced with Issue #4. This will be part of the development branch from July 10th 2014 and has been merged into master as of tag precice-20140814 or newer.

### Motivation
* The old mesh description was unsymmetrical: one solver (usually the structure solver) provides the coupling mesh by setMeshVertex, etc, while the other solver (usually the fluid solver) sets mapping positions via setReadPosition, setWritePosition, etc.
* As this may still be comprehensible for FSI coupling, it seems somehow artificial for an symmetrical coupling like the acoustic-acoustic coupling.
* With this change, we make the API symmetrical. This allows to decide at run-time which solver should provide the coupling mesh, and, thus, also which solver executes the mapping.
* The preCICE configuration file becomes slightly longer, but is now closer to the actual implementation. This should foster the user's understanding of the mesh treatment. 
  
### Changes to the API
* `setWritePosition(...)`, `setReadPosition(...)`, etc. are no longer part of the API
* the same holds for the similar functions `resetWritePosition`, etc.
* all participants can now simply call `setMeshVertex(...)` or `setMeshVertices(...)`
* `getDataID(...)` needs now a second argument `meshID` (similar for `hasDataID(...)`)
* the explicit data mapping functions changed to `mapReadDataTo(...)` and `mapWriteDataFrom(...)`

### Changes to the configuration
* the user's has to define all actual meshes now
* data names can be used multiple time throughout different meshes
* participant have to specify explicitly which meshes they use
* mappings need to be defined `from` a mesh `to` a mesh

### Example 
The following 2 configuration files should make the changes clear:

#### define data and meshes
old version
```xml                 
      <data:vector name="Stresses"/>  
      <data:vector name="Displacements"/>             

      <mesh name="WetSurface">
         <use-data name="Displacements"/>
         <use-data name="Stresses"/>
      </mesh>
```

new version
```xml
      <data:vector name="Stresses"/>
      <data:vector name="Displacements"/>
   
      <mesh name="Fluid_Nodes">
         <use-data name="Displacements"/>
      </mesh>
      <mesh name="Fluid_CellCenters">
         <use-data name="Stresses"/>   
      </mesh>
      <mesh name="Structure_Nodes">
         <use-data name="Displacements"/>   
         <use-data name="Stresses"/>
      </mesh>
```

#### define participants
old version
```xml
      <participant name="Fluid_Solver">
         <use-mesh name="WetSurface" from="Structure_Solver"/>
         <mapping:nearest-projection direction="write" mesh="WetSurface" constraint="conservative" timing="initial"/>
         <mapping:nearest-projection direction="read"  mesh="WetSurface" constraint="consistent"   timing="initial"/>
         <write-data name="Stresses"      mesh="WetSurface"/>
         <read-data  name="Displacements" mesh="WetSurface"/>
      </participant>
      
      <participant name="Structure_Solver">
         <use-mesh name="WetSurface" provide="yes"/>
         <write-data name="Displacements" mesh="WetSurface"/>
         <read-data  name="Stresses"      mesh="WetSurface"/>
      </participant>
```

new version
```xml
      <participant name="Fluid_Solver">
         <use-mesh name="Fluid_Nodes" provide="yes"/>
         <use-mesh name="Fluid_CellCenters" provide="yes"/>
         <use-mesh name="Structure_Nodes" from="Structure_Solver"/>
         <write-data name="Stresses" mesh="Fluid_CellCenters"/>
         <read-data  name="Displacements" mesh="Fluid_Nodes"/>
         <mapping:nearest-projection direction="write" from="Fluid_CellCenters" to="Structure_Nodes" constraint="consistent" timing="initial"/>
         <mapping:nearest-projection direction="read"  from="Structure_Nodes" to="Fluid_Nodes" constraint="consistent" timing="initial"/>
      </participant>
      
      <participant name="Structure_Solver">
         <use-mesh name="Structure_Nodes" provide="yes"/>
         <write-data name="Displacements" mesh="Structure_Nodes"/>
         <read-data  name="Stresses"      mesh="Structure_Nodes"/>
      </participant>
```

#### define coupling scheme (here no crucial differences)
old version
```xml
      <coupling-scheme:parallel-implicit>
         <participants first="Fluid_Solver" second="Structure_Solver"/>
         <max-time value="40.0"/>
         <time-window-size value="1e-3" valid-digits="8"/>
         <checkpoint timestep-interval="10"/>
         <max-iterations value="40"/>
         <exchange data="Stresses"        mesh="WetSurface" from="Fluid_Solver"/>
         <exchange data="Displacements" mesh="WetSurface" from="Structure_Solver"/>
         <relative-convergence-measure data="Stresses"             mesh="WetSurface" limit="1e-5"/>
         <relative-convergence-measure data="Displacements" mesh="WetSurface" limit="1e-5"/>
         <post-processing:IQN-ILS>
            <data name="Displacements" mesh="WetSurface" scaling="1.0">
            <data name="Stresses" mesh="WetSurface" scaling="1e7">
            <initial-relaxation value="0.001"/>
            <max-used-iterations value="50"/>
            <time-windows-reused value="8"/>
            <singularity-limit value="1e-10"/>
         </post-processing:IQN-ILS>
         <extrapolation-order value="2"/>
      </coupling-scheme:parallel-implicit>
```

new version
```xml
      <coupling-scheme:parallel-implicit>
         <participants first="Fluid_Solver" second="Structure_Solver"/>
         <max-time value="40.0"/>
         <time-window-size value="1e-3" valid-digits="8"/>
         <checkpoint timestep-interval="10"/>
         <max-iterations value="40"/>
         <exchange data="Forces"        mesh="Structure_Nodes" from="Fluid_Solver"/>
         <exchange data="Displacements" mesh="Structure_Nodes" from="Structure_Solver"/>
         <relative-convergence-measure data="Forces"        mesh="Structure_Nodes" limit="1e-5"/>
         <relative-convergence-measure data="Displacements" mesh="Structure_Nodes" limit="1e-5"/>
         <post-processing:IQN-ILS>
            <data name="Displacements" mesh="Structure_Nodes" scaling="1.0">
            <data name="Forces" mesh="Structure_Nodes" scaling="1e7">
            <initial-relaxation value="0.001"/>
            <max-used-iterations value="50"/>
            <time-windows-reused value="8"/>
            <singularity-limit value="1e-10"/>
         </post-processing:IQN-ILS>
         <extrapolation-order value="2"/>
      </coupling-scheme:parallel-implicit>
```