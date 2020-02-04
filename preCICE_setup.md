# Setup of preCICE

preCICE is set up via a `precice-config.xml` file. There are two files available in the tutorial repo. `precice-config-serial.xml` and `precice-config-parallel.xml`. The first corresponds to a simulation using one process for the fluid domain, while the second file refers to a simulation setup, in which SU2 is executed with several processes. Use
```
ln -sf precice-config-serial.xml precice-config.xml
```
or
```
ln -sf precice-config-parallel.xml precice-config.xml
```
to choose the serial or parallel configuration file. Note that the repo includes two bash scripts, which simplify the execution. They automatically set the above link appropriately.

A preCICE configuration file contains all the settings preCICE needs to run the coupled simulation.
For example, we need to specify the participants of the simulation, and if the coupling should be done implicitly or explicitly.
The configuration for our test case is described in the following:
```xml
<precice-configuration>
   <solver-interface dimensions="3">
```
All of the following settings are set in the `<solver-interface>` element. We specify that we do a three-dimensional simulation.
 ```xml
      <data:vector name="Forces0"/>
      <data:vector name="DisplacementDeltas0"/>
```
The vectors for the transferred data are initialized here. We want to send the forces from the fluid to the solid part and in return get the mesh displacement. The names "Forces0" and "DisplacementDeltas0" are default values and fixed in the SU2-adapter. They can not be changed by the user. The names should also be set accordingly in the `config.yml` as explained [here](https://github.com/precice/precice/wiki/CalculiX_setup).
 ```xml
      <mesh name="SU2_Mesh0">
         <use-data name="Forces0"/>
         <use-data name="DisplacementDeltas0"/>
      </mesh>

      <mesh name="Calculix_Mesh">
         <use-data name="DisplacementDeltas0"/>
         <use-data name="Forces0"/>
      </mesh>
```
In this section we specify the mesh names. The name of the SU2 mesh is again fixed to "SU2_Mesh0" and can not be changed. The name of the CalculiX mesh has to match the one specified in the `config.yml`. The comment toggled around the second line needs to be removed, in case one wants to solve the fluid domain in parallel using SU2's intrinsic mesh decomposition procedure. Thus, this line (without comments toggled) exists in `precice-config-parallel.xml` while it is removed from `precice-config-serial.xml`.
 ```xml
      <participant name="SU2_CFD">
         <!-- <master:mpi-single/> -->
         <use-mesh name="Calculix_Mesh" from="Calculix"/>
         <use-mesh name="SU2_Mesh0" provide="yes"/>
         <write-data name="Forces0" mesh="SU2_Mesh0"/>
         <read-data name="DisplacementDeltas0" mesh="SU2_Mesh0"/>
         <mapping:nearest-neighbor
            direction="write" from="SU2_Mesh0" to="Calculix_Mesh"
            constraint="conservative" timing="initial"/>
         <mapping:nearest-neighbor
                direction="read" from="Calculix_Mesh" to="SU2_Mesh0"
            constraint="consistent" timing="initial"/>
      </participant>
```
Here, the information about the communication to and from the SU2 solver is given. We specify that the forces on the interface are written and the displacements are read. The mapping of the forces and displacements between the two meshes is done by finding the nearest neighbor.
 ```xml
      <participant name="Calculix">
         <use-mesh name="Calculix_Mesh" provide="yes"/>
         <write-data name="DisplacementDeltas0" mesh="Calculix_Mesh"/>
         <read-data  name="Forces0" mesh="Calculix_Mesh"/>
         <watch-point mesh="Calculix_Mesh" name="point1" coordinate="-0.05;0.01;1"/>
      </participant>
      
```
Similar settings are chosen for CalculiX. The displacements are written and the forces are read.
The watch-point is added so that preCICE outputs displacement information at the given point -- the top of the flap. This is helpful for [visualizing](https://github.com/precice/precice/wiki/Visualization) the flap oscillation.
```xml
      <m2n:sockets from="SU2_CFD" to="Calculix" distribution-type="gather-scatter"/>
```
The communication between the two solvers is done via TCP/IP socket communication in a gather-scatter manner.
```xml
      <coupling-scheme:serial-implicit>
             <participants first="SU2_CFD" second="Calculix"/>
             <max-time-windows value="400"/>
             <time-window-size value="1e-2" />
             <exchange data="Forces0" mesh="Calculix_Mesh" from="SU2_CFD" to="Calculix"/>
             <exchange data="DisplacementDeltas0" mesh="Calculix_Mesh" from="Calculix" to="SU2_CFD" />
             <max-iterations value="50"/>
             <relative-convergence-measure limit="1e-3" data="DisplacementDeltas0" mesh="Calculix_Mesh"/>
             <relative-convergence-measure limit="1e-3" data="Forces0" mesh="Calculix_Mesh"/>
             <extrapolation-order value="2"/>
             
             <post-processing:aitken>
                <data name="DisplacementDeltas0" mesh="Calculix_Mesh"/>
                <initial-relaxation value="0.8"/>
            </post-processing:aitken>

  
        </coupling-scheme:serial-implicit>
```
The coupling between the above specified participants is done in an implicit fashion. We set the `time-window-size` and the number of time windows to be the same as in the SU2 configuration. This does not have to be the case. We could, for example, also do the coupling only every second iteration by doubling the time window size. The implicit coupling is solved via a fixed-point iteration. 
Sometimes the convergence of fixed-point iteration can be slow, especially when the interaction between the fluid and the structure is strong due to a high fluid/structure density ration or incompressibility of the flow.
In order to improve the convergence rate we use [aitken relaxation method](http://onlinelibrary.wiley.com/doi/10.1002/nme.1620010306/abstract) which adapts the relaxation factor in each iteration based on the previous iterations. We need to specify the convergence criterion, a maximum number of iterations and the fixed-point iteration method. On serial coupling scenarios, the post-processing is done by the second participant, i.e. on the data that are directly available to it (here: `DisplacementDeltas0`).

Note that the convergence rate of the fixed-point iteration can be further improved by Quasi-Newton method [IQN-ILS](https://github.com/precice/precice/wiki/Quasi-Newton-Post-Processing-Methods). Using a parallel coupling scheme can also help. To use this coupling scheme with IQN post-processing, replace the coupling scheme line with:
 ```xml
 <coupling-scheme:parallel-implicit>
 ```
and the post-processing block with:
 ```xml   
            <post-processing:IQN-ILS>
                <data name="DisplacementDeltas0" mesh="Calculix_Mesh"/>
                <data name="Forces0" mesh="Calculix_Mesh"/>
                <preconditioner type="residual-sum"/>
                <filter type="QR1" limit="1e-6"/>
                <initial-relaxation value="0.5"/>
                <max-used-iterations value="40"/>
                <time-windows-reused value="10"/>
            </post-processing:IQN-ILS>
```
Note that in parallel schemes, the post-processing can happen on more data (here: `DisplacementDeltas0` and `Forces0`), as all the coupling data correspond to the same time state.