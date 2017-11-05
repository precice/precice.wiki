A recent copy of the xml configuration reference.

```xml
<!-- TAG precice-configuration
                  Main tag containing preCICE configuration.
         (can occur 1 times) -->
<precice-configuration xmlns:data="precice.data" xmlns:communication="precice.communication" xmlns:mapping="precice.mapping" xmlns:export="precice.export" xmlns:action="precice.action" xmlns:server="precice.server" xmlns:coupling-scheme="precice.coupling-scheme" xmlns:post-processing="precice.post-processing">

   <!-- TAG log
                        Configures logging
            (can occur 0..1 times)
                ATTR enabled: Enables logging -->
      <log      enabled="{boolean}(default:'1')">

      <!-- TAG sink
               (can occur 0..* times)
                      ATTR filter: Boost Log Filter String
                      ATTR format: Boost Log Format String
                      ATTR output: Output. If type=stream it can be stdout or stderr. Otherwise it is a filename
                      ATTR type: Type of sink
                      ATTR enabled: Enables the sink -->
            <sink         filter="{string}(default:'%Severity% > debug')"         format="{string}(default:'(%Rank%) %TimeStamp(format="%H:%M:%S")% [%Module%]:%Line% in %Function%: %ColorizedSeverity%%Message%')"         output="{string}(default:'stdout')"         type="{string:'stream' or 'file'}(default:'stream')"         enabled="{boolean}(default:'1')"/>

   </log>

   <!-- TAG solver-interface
                        Configuration of simulation relevant features.
            (can occur 1 times)
                ATTR dimensions: Determines the spatial dimensionality of the configuration -->
      <solver-interface      dimensions="{integer:'2' or '3'}">

      <!-- TAG data:scalar
                              Defines a scalar data set to be assigned to meshes.
               (can occur 0..* times)
                      ATTR name: Unique name for the data set. -->
            <data:scalar         name="{string}"/>

      <!-- TAG data:vector
                              Defines a vector data set to be assigned to meshes. The number of components of each data entry depends on the spatial dimensions set in tag <solver-interface>.
               (can occur 0..* times)
                      ATTR name: Unique name for the data set. -->
            <data:vector         name="{string}"/>

      <!-- TAG mesh
                              Surface mesh consisting of vertices and (optional) of edges and triangles (only in 3D). The vertices of a mesh can carry data, configured by tag <use-data>. The mesh coordinates have to be defined by a participant (see tag <use-mesh>).
               (can occur 1..* times)
                      ATTR name: Unique name for the mesh.
                      ATTR flip-normals: Flips mesh normal vector directions. -->
            <mesh         name="{string}"         flip-normals="{boolean}(default:'0')">

         <!-- TAG use-data
                                    Assigns a before defined data set (see tag <data>) to the mesh.
                  (can occur 0..* times)
                            ATTR name: Name of the data set. -->
                  <use-data            name="{string}"/>

         <!-- TAG sub-id
                                    Every mesh has a global ID (determined by preCICE). It is possible to set additional sub-ids to distinguish parts of the mesh in queries.
                  (can occur 0..* times)
                            ATTR side:  -->
                  <sub-id            side="{integer}"/>

      </mesh>

      <!-- TAG m2n:sockets
                              Communication via Sockets.
               (can occur 0..* times)
                      ATTR port: Port number (16-bit unsigned integer) to be used for socket communiation. The default is "0", what means that the OS will dynamically search for a free port (if at least one exists) and bind it automatically.
                      ATTR distribution-type: Distribution manner of the M2N communication. "point-to-point" uses a pure point to point communication and is recommended. "gather-scatter" should only be used if at least one serial participant is used or for troubleshooting.
                      ATTR exchange-directory: Directory where connection information is exchanged. By default, the directory of startup is chosen, and both solvers have to be started in the same directory.
                      ATTR from: First participant name involved in communication. For performance reasons, we recommend to use the participant with less ranks at the coupling interface as "from" in the m2n communication.
                      ATTR network: Interface name to be used for socket communiation. Default is "lo", i.e., the local host loopback. Might be different on supercomputing systems, e.g. "ib0" for the InfiniBand on SuperMUC
                      ATTR to: Second participant name involved in communication. -->
            <m2n:sockets         port="{integer}(default:'0')"         distribution-type="{string:'gather-scatter' or 'point-to-point'}(default:'point-to-point')"         exchange-directory="{string}(default:'')"         from="{string}"         network="{string}(default:'lo')"         to="{string}"/>

      <!-- TAG m2n:mpi
                              Communication via MPI with startup in separated communication spaces.
               (can occur 0..* times)
                      ATTR distribution-type: Distribution manner of the M2N communication. "point-to-point" uses a pure point to point communication and is recommended. "gather-scatter" should only be used if at least one serial participant is used or for troubleshooting.
                      ATTR exchange-directory: Directory where connection information is exchanged. By default, the directory of startup is chosen, and both solvers have to be started in the same directory.
                      ATTR from: First participant name involved in communication. For performance reasons, we recommend to use the participant with less ranks at the coupling interface as "from" in the m2n communication.
                      ATTR to: Second participant name involved in communication. -->
            <m2n:mpi         distribution-type="{string:'gather-scatter' or 'point-to-point'}(default:'point-to-point')"         exchange-directory="{string}(default:'')"         from="{string}"         to="{string}"/>

      <!-- TAG m2n:mpi-single
                              Communication via MPI with startup in common communication space.
               (can occur 0..* times)
                      ATTR distribution-type: Distribution manner of the M2N communication ."point-to-point" uses a pure point to point communication and is recommended. "gather-scatter" should only be used if at least one serial participant is used or for troubleshooting.
                      ATTR from: First participant name involved in communication. For performance reasons, we recommend to use the participant with less ranks at the coupling interface as "from" in the m2n communication.
                      ATTR to: Second participant name involved in communication. -->
            <m2n:mpi-single         distribution-type="{string:'gather-scatter'}(default:'gather-scatter')"         from="{string}"         to="{string}"/>

      <!-- TAG participant
                              Represents one solver using preCICE. At least two participants have to be defined.
               (can occur 1..* times)
                      ATTR name: Name of the participant. Has to match the name given on construction of the precice::SolverInterface object used by the participant. -->
            <participant         name="{string}">

         <!-- TAG write-data
                                    Sets data to be written by the participant to preCICE. Data is defined by using the <data> tag.
                  (can occur 0..* times)
                            ATTR mesh: Mesh the data belongs to. If data should be read/written to several meshes, this has to be specified separately for each mesh.
                            ATTR name: Name of the data. -->
                  <write-data            mesh="{string}"            name="{string}"/>

         <!-- TAG read-data
                                    Sets data to be read by the participant from preCICE. Data is defined by using the <data> tag.
                  (can occur 0..* times)
                            ATTR mesh: Mesh the data belongs to. If data should be read/written to several meshes, this has to be specified separately for each mesh.
                            ATTR name: Name of the data. -->
                  <read-data            mesh="{string}"            name="{string}"/>

         <!-- TAG mapping:rbf-thin-plate-splines
                  (can occur 0..* times)
                            ATTR constraint: 
                            ATTR direction: 
                            ATTR from: 
                            ATTR timing: 
                            ATTR to: 
                            ATTR x-dead: If set to true, the x axis will be ignored for the mapping
                            ATTR y-dead: If set to true, the y axis will be ignored for the mapping
                            ATTR z-dead: If set to true, the z axis will be ignored for the mapping -->
                  <mapping:rbf-thin-plate-splines            constraint="{string:'conservative' or 'consistent'}"            direction="{string:'write' or 'read'}"            from="{string}"            timing="{string:'initial' or 'onadvance' or 'ondemand'}(default:'initial')"            to="{string}"            x-dead="{boolean}(default:'0')"            y-dead="{boolean}(default:'0')"            z-dead="{boolean}(default:'0')"/>

         <!-- TAG mapping:rbf-multiquadrics
                  (can occur 0..* times)
                            ATTR shape-parameter: Specific shape parameter for RBF basis function.
                            ATTR constraint: 
                            ATTR direction: 
                            ATTR from: 
                            ATTR timing: 
                            ATTR to: 
                            ATTR x-dead: If set to true, the x axis will be ignored for the mapping
                            ATTR y-dead: If set to true, the y axis will be ignored for the mapping
                            ATTR z-dead: If set to true, the z axis will be ignored for the mapping -->
                  <mapping:rbf-multiquadrics            shape-parameter="{float}"            constraint="{string:'conservative' or 'consistent'}"            direction="{string:'write' or 'read'}"            from="{string}"            timing="{string:'initial' or 'onadvance' or 'ondemand'}(default:'initial')"            to="{string}"            x-dead="{boolean}(default:'0')"            y-dead="{boolean}(default:'0')"            z-dead="{boolean}(default:'0')"/>

         <!-- TAG mapping:rbf-inverse-multiquadrics
                  (can occur 0..* times)
                            ATTR shape-parameter: Specific shape parameter for RBF basis function.
                            ATTR constraint: 
                            ATTR direction: 
                            ATTR from: 
                            ATTR timing: 
                            ATTR to: 
                            ATTR x-dead: If set to true, the x axis will be ignored for the mapping
                            ATTR y-dead: If set to true, the y axis will be ignored for the mapping
                            ATTR z-dead: If set to true, the z axis will be ignored for the mapping -->
                  <mapping:rbf-inverse-multiquadrics            shape-parameter="{float}"            constraint="{string:'conservative' or 'consistent'}"            direction="{string:'write' or 'read'}"            from="{string}"            timing="{string:'initial' or 'onadvance' or 'ondemand'}(default:'initial')"            to="{string}"            x-dead="{boolean}(default:'0')"            y-dead="{boolean}(default:'0')"            z-dead="{boolean}(default:'0')"/>

         <!-- TAG mapping:rbf-volume-splines
                  (can occur 0..* times)
                            ATTR constraint: 
                            ATTR direction: 
                            ATTR from: 
                            ATTR timing: 
                            ATTR to: 
                            ATTR x-dead: If set to true, the x axis will be ignored for the mapping
                            ATTR y-dead: If set to true, the y axis will be ignored for the mapping
                            ATTR z-dead: If set to true, the z axis will be ignored for the mapping -->
                  <mapping:rbf-volume-splines            constraint="{string:'conservative' or 'consistent'}"            direction="{string:'write' or 'read'}"            from="{string}"            timing="{string:'initial' or 'onadvance' or 'ondemand'}(default:'initial')"            to="{string}"            x-dead="{boolean}(default:'0')"            y-dead="{boolean}(default:'0')"            z-dead="{boolean}(default:'0')"/>

         <!-- TAG mapping:rbf-gaussian
                  (can occur 0..* times)
                            ATTR shape-parameter: Specific shape parameter for RBF basis function.
                            ATTR constraint: 
                            ATTR direction: 
                            ATTR from: 
                            ATTR timing: 
                            ATTR to: 
                            ATTR x-dead: If set to true, the x axis will be ignored for the mapping
                            ATTR y-dead: If set to true, the y axis will be ignored for the mapping
                            ATTR z-dead: If set to true, the z axis will be ignored for the mapping -->
                  <mapping:rbf-gaussian            shape-parameter="{float}"            constraint="{string:'conservative' or 'consistent'}"            direction="{string:'write' or 'read'}"            from="{string}"            timing="{string:'initial' or 'onadvance' or 'ondemand'}(default:'initial')"            to="{string}"            x-dead="{boolean}(default:'0')"            y-dead="{boolean}(default:'0')"            z-dead="{boolean}(default:'0')"/>

         <!-- TAG mapping:rbf-compact-tps-c2
                  (can occur 0..* times)
                            ATTR support-radius: Support radius of each RBF basis function (global choice).
                            ATTR constraint: 
                            ATTR direction: 
                            ATTR from: 
                            ATTR timing: 
                            ATTR to: 
                            ATTR x-dead: If set to true, the x axis will be ignored for the mapping
                            ATTR y-dead: If set to true, the y axis will be ignored for the mapping
                            ATTR z-dead: If set to true, the z axis will be ignored for the mapping -->
                  <mapping:rbf-compact-tps-c2            support-radius="{float}"            constraint="{string:'conservative' or 'consistent'}"            direction="{string:'write' or 'read'}"            from="{string}"            timing="{string:'initial' or 'onadvance' or 'ondemand'}(default:'initial')"            to="{string}"            x-dead="{boolean}(default:'0')"            y-dead="{boolean}(default:'0')"            z-dead="{boolean}(default:'0')"/>

         <!-- TAG mapping:rbf-compact-polynomial-c0
                  (can occur 0..* times)
                            ATTR support-radius: Support radius of each RBF basis function (global choice).
                            ATTR constraint: 
                            ATTR direction: 
                            ATTR from: 
                            ATTR timing: 
                            ATTR to: 
                            ATTR x-dead: If set to true, the x axis will be ignored for the mapping
                            ATTR y-dead: If set to true, the y axis will be ignored for the mapping
                            ATTR z-dead: If set to true, the z axis will be ignored for the mapping -->
                  <mapping:rbf-compact-polynomial-c0            support-radius="{float}"            constraint="{string:'conservative' or 'consistent'}"            direction="{string:'write' or 'read'}"            from="{string}"            timing="{string:'initial' or 'onadvance' or 'ondemand'}(default:'initial')"            to="{string}"            x-dead="{boolean}(default:'0')"            y-dead="{boolean}(default:'0')"            z-dead="{boolean}(default:'0')"/>

         <!-- TAG mapping:rbf-compact-polynomial-c6
                  (can occur 0..* times)
                            ATTR support-radius: Support radius of each RBF basis function (global choice).
                            ATTR constraint: 
                            ATTR direction: 
                            ATTR from: 
                            ATTR timing: 
                            ATTR to: 
                            ATTR x-dead: If set to true, the x axis will be ignored for the mapping
                            ATTR y-dead: If set to true, the y axis will be ignored for the mapping
                            ATTR z-dead: If set to true, the z axis will be ignored for the mapping -->
                  <mapping:rbf-compact-polynomial-c6            support-radius="{float}"            constraint="{string:'conservative' or 'consistent'}"            direction="{string:'write' or 'read'}"            from="{string}"            timing="{string:'initial' or 'onadvance' or 'ondemand'}(default:'initial')"            to="{string}"            x-dead="{boolean}(default:'0')"            y-dead="{boolean}(default:'0')"            z-dead="{boolean}(default:'0')"/>

         <!-- TAG mapping:petrbf-thin-plate-splines
                  (can occur 0..* times)
                            ATTR solver-rtol: Solver relative tolerance for convergence
                            ATTR constraint: 
                            ATTR direction: 
                            ATTR from: 
                            ATTR polynomial: Toggles use of the global polynomial
                            ATTR preallocation: Sets kind of preallocaiton for PETSc RBF implementation
                            ATTR timing: 
                            ATTR to: 
                            ATTR x-dead: If set to true, the x axis will be ignored for the mapping
                            ATTR y-dead: If set to true, the y axis will be ignored for the mapping
                            ATTR z-dead: If set to true, the z axis will be ignored for the mapping -->
                  <mapping:petrbf-thin-plate-splines            solver-rtol="{float}(default:'1e-09')"            constraint="{string:'conservative' or 'consistent'}"            direction="{string:'write' or 'read'}"            from="{string}"            polynomial="{string}(default:'on')"            preallocation="{string}(default:'off')"            timing="{string:'initial' or 'onadvance' or 'ondemand'}(default:'initial')"            to="{string}"            x-dead="{boolean}(default:'0')"            y-dead="{boolean}(default:'0')"            z-dead="{boolean}(default:'0')"/>

         <!-- TAG mapping:petrbf-multiquadrics
                  (can occur 0..* times)
                            ATTR shape-parameter: Specific shape parameter for RBF basis function.
                            ATTR solver-rtol: Solver relative tolerance for convergence
                            ATTR constraint: 
                            ATTR direction: 
                            ATTR from: 
                            ATTR polynomial: Toggles use of the global polynomial
                            ATTR preallocation: Sets kind of preallocaiton for PETSc RBF implementation
                            ATTR timing: 
                            ATTR to: 
                            ATTR x-dead: If set to true, the x axis will be ignored for the mapping
                            ATTR y-dead: If set to true, the y axis will be ignored for the mapping
                            ATTR z-dead: If set to true, the z axis will be ignored for the mapping -->
                  <mapping:petrbf-multiquadrics            shape-parameter="{float}"            solver-rtol="{float}(default:'1e-09')"            constraint="{string:'conservative' or 'consistent'}"            direction="{string:'write' or 'read'}"            from="{string}"            polynomial="{string}(default:'on')"            preallocation="{string}(default:'off')"            timing="{string:'initial' or 'onadvance' or 'ondemand'}(default:'initial')"            to="{string}"            x-dead="{boolean}(default:'0')"            y-dead="{boolean}(default:'0')"            z-dead="{boolean}(default:'0')"/>

         <!-- TAG mapping:petrbf-inverse-multiquadrics
                  (can occur 0..* times)
                            ATTR shape-parameter: Specific shape parameter for RBF basis function.
                            ATTR solver-rtol: Solver relative tolerance for convergence
                            ATTR constraint: 
                            ATTR direction: 
                            ATTR from: 
                            ATTR polynomial: Toggles use of the global polynomial
                            ATTR preallocation: Sets kind of preallocaiton for PETSc RBF implementation
                            ATTR timing: 
                            ATTR to: 
                            ATTR x-dead: If set to true, the x axis will be ignored for the mapping
                            ATTR y-dead: If set to true, the y axis will be ignored for the mapping
                            ATTR z-dead: If set to true, the z axis will be ignored for the mapping -->
                  <mapping:petrbf-inverse-multiquadrics            shape-parameter="{float}"            solver-rtol="{float}(default:'1e-09')"            constraint="{string:'conservative' or 'consistent'}"            direction="{string:'write' or 'read'}"            from="{string}"            polynomial="{string}(default:'on')"            preallocation="{string}(default:'off')"            timing="{string:'initial' or 'onadvance' or 'ondemand'}(default:'initial')"            to="{string}"            x-dead="{boolean}(default:'0')"            y-dead="{boolean}(default:'0')"            z-dead="{boolean}(default:'0')"/>

         <!-- TAG mapping:petrbf-volume-splines
                  (can occur 0..* times)
                            ATTR solver-rtol: Solver relative tolerance for convergence
                            ATTR constraint: 
                            ATTR direction: 
                            ATTR from: 
                            ATTR polynomial: Toggles use of the global polynomial
                            ATTR preallocation: Sets kind of preallocaiton for PETSc RBF implementation
                            ATTR timing: 
                            ATTR to: 
                            ATTR x-dead: If set to true, the x axis will be ignored for the mapping
                            ATTR y-dead: If set to true, the y axis will be ignored for the mapping
                            ATTR z-dead: If set to true, the z axis will be ignored for the mapping -->
                  <mapping:petrbf-volume-splines            solver-rtol="{float}(default:'1e-09')"            constraint="{string:'conservative' or 'consistent'}"            direction="{string:'write' or 'read'}"            from="{string}"            polynomial="{string}(default:'on')"            preallocation="{string}(default:'off')"            timing="{string:'initial' or 'onadvance' or 'ondemand'}(default:'initial')"            to="{string}"            x-dead="{boolean}(default:'0')"            y-dead="{boolean}(default:'0')"            z-dead="{boolean}(default:'0')"/>

         <!-- TAG mapping:petrbf-gaussian
                  (can occur 0..* times)
                            ATTR shape-parameter: Specific shape parameter for RBF basis function.
                            ATTR solver-rtol: Solver relative tolerance for convergence
                            ATTR constraint: 
                            ATTR direction: 
                            ATTR from: 
                            ATTR polynomial: Toggles use of the global polynomial
                            ATTR preallocation: Sets kind of preallocaiton for PETSc RBF implementation
                            ATTR timing: 
                            ATTR to: 
                            ATTR x-dead: If set to true, the x axis will be ignored for the mapping
                            ATTR y-dead: If set to true, the y axis will be ignored for the mapping
                            ATTR z-dead: If set to true, the z axis will be ignored for the mapping -->
                  <mapping:petrbf-gaussian            shape-parameter="{float}"            solver-rtol="{float}(default:'1e-09')"            constraint="{string:'conservative' or 'consistent'}"            direction="{string:'write' or 'read'}"            from="{string}"            polynomial="{string}(default:'on')"            preallocation="{string}(default:'off')"            timing="{string:'initial' or 'onadvance' or 'ondemand'}(default:'initial')"            to="{string}"            x-dead="{boolean}(default:'0')"            y-dead="{boolean}(default:'0')"            z-dead="{boolean}(default:'0')"/>

         <!-- TAG mapping:petrbf-compact-tps-c2
                  (can occur 0..* times)
                            ATTR solver-rtol: Solver relative tolerance for convergence
                            ATTR support-radius: Support radius of each RBF basis function (global choice).
                            ATTR constraint: 
                            ATTR direction: 
                            ATTR from: 
                            ATTR polynomial: Toggles use of the global polynomial
                            ATTR preallocation: Sets kind of preallocaiton for PETSc RBF implementation
                            ATTR timing: 
                            ATTR to: 
                            ATTR x-dead: If set to true, the x axis will be ignored for the mapping
                            ATTR y-dead: If set to true, the y axis will be ignored for the mapping
                            ATTR z-dead: If set to true, the z axis will be ignored for the mapping -->
                  <mapping:petrbf-compact-tps-c2            solver-rtol="{float}(default:'1e-09')"            support-radius="{float}"            constraint="{string:'conservative' or 'consistent'}"            direction="{string:'write' or 'read'}"            from="{string}"            polynomial="{string}(default:'on')"            preallocation="{string}(default:'off')"            timing="{string:'initial' or 'onadvance' or 'ondemand'}(default:'initial')"            to="{string}"            x-dead="{boolean}(default:'0')"            y-dead="{boolean}(default:'0')"            z-dead="{boolean}(default:'0')"/>

         <!-- TAG mapping:petrbf-compact-polynomial-c0
                  (can occur 0..* times)
                            ATTR solver-rtol: Solver relative tolerance for convergence
                            ATTR support-radius: Support radius of each RBF basis function (global choice).
                            ATTR constraint: 
                            ATTR direction: 
                            ATTR from: 
                            ATTR polynomial: Toggles use of the global polynomial
                            ATTR preallocation: Sets kind of preallocaiton for PETSc RBF implementation
                            ATTR timing: 
                            ATTR to: 
                            ATTR x-dead: If set to true, the x axis will be ignored for the mapping
                            ATTR y-dead: If set to true, the y axis will be ignored for the mapping
                            ATTR z-dead: If set to true, the z axis will be ignored for the mapping -->
                  <mapping:petrbf-compact-polynomial-c0            solver-rtol="{float}(default:'1e-09')"            support-radius="{float}"            constraint="{string:'conservative' or 'consistent'}"            direction="{string:'write' or 'read'}"            from="{string}"            polynomial="{string}(default:'on')"            preallocation="{string}(default:'off')"            timing="{string:'initial' or 'onadvance' or 'ondemand'}(default:'initial')"            to="{string}"            x-dead="{boolean}(default:'0')"            y-dead="{boolean}(default:'0')"            z-dead="{boolean}(default:'0')"/>

         <!-- TAG mapping:petrbf-compact-polynomial-c6
                  (can occur 0..* times)
                            ATTR solver-rtol: Solver relative tolerance for convergence
                            ATTR support-radius: Support radius of each RBF basis function (global choice).
                            ATTR constraint: 
                            ATTR direction: 
                            ATTR from: 
                            ATTR polynomial: Toggles use of the global polynomial
                            ATTR preallocation: Sets kind of preallocaiton for PETSc RBF implementation
                            ATTR timing: 
                            ATTR to: 
                            ATTR x-dead: If set to true, the x axis will be ignored for the mapping
                            ATTR y-dead: If set to true, the y axis will be ignored for the mapping
                            ATTR z-dead: If set to true, the z axis will be ignored for the mapping -->
                  <mapping:petrbf-compact-polynomial-c6            solver-rtol="{float}(default:'1e-09')"            support-radius="{float}"            constraint="{string:'conservative' or 'consistent'}"            direction="{string:'write' or 'read'}"            from="{string}"            polynomial="{string}(default:'on')"            preallocation="{string}(default:'off')"            timing="{string:'initial' or 'onadvance' or 'ondemand'}(default:'initial')"            to="{string}"            x-dead="{boolean}(default:'0')"            y-dead="{boolean}(default:'0')"            z-dead="{boolean}(default:'0')"/>

         <!-- TAG mapping:nearest-neighbor
                  (can occur 0..* times)
                            ATTR constraint: 
                            ATTR direction: 
                            ATTR from: 
                            ATTR timing: 
                            ATTR to:  -->
                  <mapping:nearest-neighbor            constraint="{string:'conservative' or 'consistent'}"            direction="{string:'write' or 'read'}"            from="{string}"            timing="{string:'initial' or 'onadvance' or 'ondemand'}(default:'initial')"            to="{string}"/>

         <!-- TAG mapping:nearest-projection
                  (can occur 0..* times)
                            ATTR constraint: 
                            ATTR direction: 
                            ATTR from: 
                            ATTR timing: 
                            ATTR to:  -->
                  <mapping:nearest-projection            constraint="{string:'conservative' or 'consistent'}"            direction="{string:'write' or 'read'}"            from="{string}"            timing="{string:'initial' or 'onadvance' or 'ondemand'}(default:'initial')"            to="{string}"/>

         <!-- TAG action:add-to-coordinates
                                    Adds data values to mesh vertex coordinates. Data type has to be vector.
                  (can occur 0..* times)
                            ATTR mesh: Determines mesh used in action.
                            ATTR timing: Determines when (relative to advancing the coupling scheme) the action is executed. -->
                  <action:add-to-coordinates            mesh="{string}"            timing="{string:'regular-prior' or 'regular-post' or 'on-exchange-prior' or 'on-exchange-post' or 'on-timestep-complete-post'}">

            <!-- TAG source-data
                                          Data to read from and write to.
                     (can occur 1 times)
                                  ATTR name: Name of data. -->
                        <source-data               name="{string}"/>

         </action:add-to-coordinates>

         <!-- TAG action:subtract-from-coordinates
                                    Subtracts data values to mesh vertex coordinates. Data type has to be vector.
                  (can occur 0..* times)
                            ATTR mesh: Determines mesh used in action.
                            ATTR timing: Determines when (relative to advancing the coupling scheme) the action is executed. -->
                  <action:subtract-from-coordinates            mesh="{string}"            timing="{string:'regular-prior' or 'regular-post' or 'on-exchange-prior' or 'on-exchange-post' or 'on-timestep-complete-post'}">

            <!-- TAG source-data
                                          Data to read from and write to.
                     (can occur 1 times)
                                  ATTR name: Name of data. -->
                        <source-data               name="{string}"/>

         </action:subtract-from-coordinates>

         <!-- TAG action:multiply-by-area
                                    Multiplies data values with mesh area associated to vertex holding the value.
                  (can occur 0..* times)
                            ATTR mesh: Determines mesh used in action.
                            ATTR timing: Determines when (relative to advancing the coupling scheme) the action is executed. -->
                  <action:multiply-by-area            mesh="{string}"            timing="{string:'regular-prior' or 'regular-post' or 'on-exchange-prior' or 'on-exchange-post' or 'on-timestep-complete-post'}">

            <!-- TAG target-data
                     (can occur 1 times)
                                  ATTR name: Name of data. -->
                        <target-data               name="{string}"/>

         </action:multiply-by-area>

         <!-- TAG action:divide-by-area
                                    Divides data values by mesh area associated to vertex holding the value.
                  (can occur 0..* times)
                            ATTR mesh: Determines mesh used in action.
                            ATTR timing: Determines when (relative to advancing the coupling scheme) the action is executed. -->
                  <action:divide-by-area            mesh="{string}"            timing="{string:'regular-prior' or 'regular-post' or 'on-exchange-prior' or 'on-exchange-post' or 'on-timestep-complete-post'}">

            <!-- TAG target-data
                     (can occur 1 times)
                                  ATTR name: Name of data. -->
                        <target-data               name="{string}"/>

         </action:divide-by-area>

         <!-- TAG action:scale-by-computed-dt-ratio
                                    Multiplies source data values by ratio of full dt / last computed dt, and writes the result into target data.
                  (can occur 0..* times)
                            ATTR mesh: Determines mesh used in action.
                            ATTR timing: Determines when (relative to advancing the coupling scheme) the action is executed. -->
                  <action:scale-by-computed-dt-ratio            mesh="{string}"            timing="{string:'regular-prior' or 'regular-post' or 'on-exchange-prior' or 'on-exchange-post' or 'on-timestep-complete-post'}">

            <!-- TAG source-data
                                          Data to read from and write to.
                     (can occur 1 times)
                                  ATTR name: Name of data. -->
                        <source-data               name="{string}"/>

            <!-- TAG target-data
                     (can occur 1 times)
                                  ATTR name: Name of data. -->
                        <target-data               name="{string}"/>

         </action:scale-by-computed-dt-ratio>

         <!-- TAG action:scale-by-computed-dt-part-ratio
                                    Multiplies source data values by ratio of full dt / computed dt part, and writes the result into target data.
                  (can occur 0..* times)
                            ATTR mesh: Determines mesh used in action.
                            ATTR timing: Determines when (relative to advancing the coupling scheme) the action is executed. -->
                  <action:scale-by-computed-dt-part-ratio            mesh="{string}"            timing="{string:'regular-prior' or 'regular-post' or 'on-exchange-prior' or 'on-exchange-post' or 'on-timestep-complete-post'}">

            <!-- TAG source-data
                                          Data to read from and write to.
                     (can occur 1 times)
                                  ATTR name: Name of data. -->
                        <source-data               name="{string}"/>

            <!-- TAG target-data
                     (can occur 1 times)
                                  ATTR name: Name of data. -->
                        <target-data               name="{string}"/>

         </action:scale-by-computed-dt-part-ratio>

         <!-- TAG action:scale-by-dt
                                    Multiplies source data values by last computed dt, and writes the result into target data.
                  (can occur 0..* times)
                            ATTR mesh: Determines mesh used in action.
                            ATTR timing: Determines when (relative to advancing the coupling scheme) the action is executed. -->
                  <action:scale-by-dt            mesh="{string}"            timing="{string:'regular-prior' or 'regular-post' or 'on-exchange-prior' or 'on-exchange-post' or 'on-timestep-complete-post'}">

            <!-- TAG source-data
                                          Data to read from and write to.
                     (can occur 1 times)
                                  ATTR name: Name of data. -->
                        <source-data               name="{string}"/>

            <!-- TAG target-data
                     (can occur 1 times)
                                  ATTR name: Name of data. -->
                        <target-data               name="{string}"/>

         </action:scale-by-dt>

         <!-- TAG action:compute-curvature
                                    Computes curvature values at mesh vertices.
                  (can occur 0..* times)
                            ATTR mesh: Determines mesh used in action.
                            ATTR timing: Determines when (relative to advancing the coupling scheme) the action is executed. -->
                  <action:compute-curvature            mesh="{string}"            timing="{string:'regular-prior' or 'regular-post' or 'on-exchange-prior' or 'on-exchange-post' or 'on-timestep-complete-post'}">

            <!-- TAG target-data
                     (can occur 1 times)
                                  ATTR name: Name of data. -->
                        <target-data               name="{string}"/>

         </action:compute-curvature>

         <!-- TAG action:python
                                    Calls Python script to execute action. See preCICE file "src/action/PythonAction.py" for an overview.
                  (can occur 0..* times)
                            ATTR mesh: Determines mesh used in action.
                            ATTR timing: Determines when (relative to advancing the coupling scheme) the action is executed. -->
                  <action:python            mesh="{string}"            timing="{string:'regular-prior' or 'regular-post' or 'on-exchange-prior' or 'on-exchange-post' or 'on-timestep-complete-post'}">

            <!-- TAG path
                                            If it doesn't occur, the current path is used
                     (can occur 0..1 times)
                                  ATTR name:  -->
                        <path               name="{string}"/>

            <!-- TAG module
                                          Name of Python module, i.e. Python script file without file ending. The module name has to differ from existing (library) modules, otherwise, the existing module will be loaded instead of the user script.
                     (can occur 1 times)
                                  ATTR name:  -->
                        <module               name="{string}"/>

            <!-- TAG source-data
                                          Source data to be read is handed to the Python module. Can be omitted, if only a target data is needed.
                     (can occur 0..1 times)
                                  ATTR name:  -->
                        <source-data               name="{string}"/>

            <!-- TAG target-data
                                            Can be omitted, if only source data is needed.
                     (can occur 0..1 times)
                                  ATTR name:  -->
                        <target-data               name="{string}"/>

         </action:python>

         <!-- TAG export:vtk
                                    Exports meshes to VTK text files.
                  (can occur 0..* times)
                            ATTR timestep-interval: preCICE timestep interval for export of files. Choose -1 for no exports.
                            ATTR directory: Directory to export the files to.
                            ATTR every-iteration: Exports in every coupling (sub)iteration. For debug purposes.
                            ATTR normals: If set to on/yes, mesh normals (if available) are added to the export.
                            ATTR trigger-solver: If set to on/yes, an action requirement is set for the participant with frequency defined by attribute timestep-interval. -->
                  <export:vtk            timestep-interval="{integer}(default:'1')"            directory="{string}(default:'')"            every-iteration="{boolean}(default:'0')"            normals="{boolean}(default:'1')"            trigger-solver="{boolean}(default:'0')"/>

         <!-- TAG export:vrml
                                    Exports meshes to VRML 1.0 text files.
                  (can occur 0..* times)
                            ATTR timestep-interval: preCICE timestep interval for export of files. Choose -1 for no exports.
                            ATTR directory: Directory to export the files to.
                            ATTR every-iteration: Exports in every coupling (sub)iteration. For debug purposes.
                            ATTR normals: If set to on/yes, mesh normals (if available) are added to the export.
                            ATTR trigger-solver: If set to on/yes, an action requirement is set for the participant with frequency defined by attribute timestep-interval. -->
                  <export:vrml            timestep-interval="{integer}(default:'1')"            directory="{string}(default:'')"            every-iteration="{boolean}(default:'0')"            normals="{boolean}(default:'1')"            trigger-solver="{boolean}(default:'0')"/>

         <!-- TAG watch-point
                                    A watch point can be used to follow the transient changes of data and mesh vertex coordinates at a given point
                  (can occur 0..* times)
                            ATTR mesh: Mesh to be watched.
                            ATTR name: Name of the watch point. Is taken in combination with the participant name to construct the filename the watch point data is written to.
                            ATTR coordinate: The coordinates of the watch point. If the watch point is not put exactly on the mesh to observe, the closest projection of the point onto the mesh is considered instead, and values/coordinates are interpolated linearly to that point. -->
                  <watch-point            mesh="{string}"            name="{string}"            coordinate="{vector}"/>

         <!-- TAG use-mesh
                                    Makes a mesh (see tag <mesh> available to a participant.
                  (can occur 0..* times)
                            ATTR safety-factor: If a mesh is received from another partipant (see tag <from>), it needs to bedecomposed at the receiving participant. To speed up this process, a geometric filter (see tag <geometric-filter>), i.e. filtering by bounding boxes around the local mesh, can be used. This safety factor defines by which factor this local information is increased. An example: 0.1 means that the bounding box is 110% of its original size.
                            ATTR from: Makes a mesh (see tag <mesh> available to a participant.If a created mesh should be used by another solver, this attribute has to specify the creating participant's name. The creator has to use the attribute "provide" to signal he is providing the mesh geometry.
                            ATTR geometric-filter: If a mesh is received from another partipant (see tag <from>), it needs to bedecomposed at the receiving participant. To speed up this process, a geometric filter, i.e. filtering by bounding boxes around the local mesh, can be used. 2 different variants are implemented: a "filter-first" strategy, which is beneficial for a huge mesh and a low number of processors, and a "broadcast/filter" strategy, which performs better for a very high number of processors. Both result in the same distribution (if the safety factor is sufficiently large).For very asymmetric cases, the filter can also be switched off completely ("no-filter").
                            ATTR name: Name of the mesh.
                            ATTR provide: If a mesh is received from another partipant (see tag <from>), it needs to bedecomposed at the receiving participant. To speed up this process, a geometric filter, i.e. filtering by bounding boxes around the local mesh, can be used. 2 different variants are implemented: a "filter-first" strategy, which is beneficial for a huge mesh and a low number of processors, and a "broadcast/filter" strategy, which performs better for a very high number of processors. Both result in the same distribution (if the safety factor is sufficiently large).For very asymmetric cases, the filter can also be switched off completely ("no-filter").If this attribute is set to "on", the participant has to create the mesh geometry before initializing preCICE. -->
                  <use-mesh            safety-factor="{float}(default:'0.1')"            from="{string}(default:'')"            geometric-filter="{string:'filter-first' or 'broadcast-filter' or 'no-filter'}(default:'broadcast-filter')"            name="{string}"            provide="{boolean}(default:'0')"/>

         <!-- TAG server:sockets
                                    When a solver runs in parallel, it can use preCICE in form of a separately running server (deprecated feature). This is enabled by this tag. The communication between participant and server is done by sockets.
                  (can occur 0..1 times)
                            ATTR port: Port number (16-bit unsigned integer) to be used for socket communiation. The default is "0", what means that OS will dynamically search for a free port (if at least one exists) and bind it automatically.
                            ATTR exchange-directory: Directory where connection information is exchanged. By default, the directory of startup is chosen, and both solvers have to be started in the same directory.
                            ATTR network: Network name to be used for socket communiation. Default is "lo", i.e., the local host loopback. -->
                  <server:sockets            port="{integer}(default:'0')"            exchange-directory="{string}(default:'')"            network="{string}(default:'lo')"/>

         <!-- TAG server:mpi
                                    When a solver runs in parallel, it can use preCICE in form of a separately running server (deprecated feature). This is enabled by this tag. The communication between participant and server is done by mpi with startup in separated communication spaces.
                  (can occur 0..1 times)
                            ATTR exchange-directory: Directory where connection information is exchanged. By default, the directory of startup is chosen, and both solvers have to be started in the same directory. -->
                  <server:mpi            exchange-directory="{string}(default:'')"/>

         <!-- TAG server:mpi-single
                                    When a solver runs in parallel, it can use preCICE in form of a separately running server (deprecated feature). This is enabled by this tag. The communication between participant and server is done by mpi with startup in a common communication space.
                  (can occur 0..1 times) -->
                  <server:mpi-single/>

         <!-- TAG master:sockets
                                    A solver in parallel has to use either a Master or a Server (Master is recommended), but not both. If you use a Master, you do not have to start-up a further executable, all communication is handled peer to peer. One solver process becomes the  Master handling the synchronization of all slaves. Here, you define then  the communication between the Master and all slaves. The communication between Master and slaves is done by sockets.
                  (can occur 0..1 times)
                            ATTR port: Port number (16-bit unsigned integer) to be used for socket communiation. The default is "0", what means that OS will dynamically search for a free port (if at least one exists) and bind it automatically.
                            ATTR exchange-directory: Directory where connection information is exchanged. By default, the directory of startup is chosen.
                            ATTR network: Network name to be used for socket communiation. Default is "lo", i.e., the local host loopback. -->
                  <master:sockets            port="{integer}(default:'0')"            exchange-directory="{string}(default:'')"            network="{string}(default:'lo')"/>

         <!-- TAG master:mpi
                                    A solver in parallel has to use either a Master or a Server (Master is recommended), but not both. If you use a Master, you do not have to start-up a further executable, all communication is handled peer to peer. One solver process becomes the  Master handling the synchronization of all slaves. Here, you define then  the communication between the Master and all slaves. The communication between Master and slaves is done by mpi with startup in separated communication spaces.
                  (can occur 0..1 times)
                            ATTR exchange-directory: Directory where connection information is exchanged. By default, the directory of startup is chosen. -->
                  <master:mpi            exchange-directory="{string}(default:'')"/>

         <!-- TAG master:mpi-single
                                    A solver in parallel has to use either a Master or a Server (Master is recommended), but not both. If you use a Master, you do not have to start-up a further executable, all communication is handled peer to peer. One solver process becomes the  Master handling the synchronization of all slaves. Here, you define then  the communication between the Master and all slaves. The communication between Master and slaves is done by mpi with startup in one communication spaces. (This choice is recommended)
                  (can occur 0..1 times) -->
                  <master:mpi-single/>

      </participant>

      <!-- TAG coupling-scheme:serial-explicit
                              Explicit coupling scheme according to conventional serial staggered procedure (CSS).
               (can occur 0..* times) -->
            <coupling-scheme:serial-explicit>

         <!-- TAG max-time
                  (can occur 0..1 times)
                            ATTR value:  -->
                  <max-time            value="{float}"/>

         <!-- TAG max-timesteps
                  (can occur 0..1 times)
                            ATTR value:  -->
                  <max-timesteps            value="{integer}"/>

         <!-- TAG timestep-length
                  (can occur 1 times)
                            ATTR value: 
                            ATTR valid-digits: 
                            ATTR method:  -->
                  <timestep-length            value="{float}(default:'-1')"            valid-digits="{integer}(default:'10')"            method="{string:'fixed' or 'first-participant'}(default:'fixed')"/>

         <!-- TAG participants
                  (can occur 1 times)
                            ATTR first: 
                            ATTR second:  -->
                  <participants            first="{string}"            second="{string}"/>

         <!-- TAG exchange
                  (can occur 1..* times)
                            ATTR data: 
                            ATTR from: 
                            ATTR mesh: 
                            ATTR to: 
                            ATTR initialize:  -->
                  <exchange            data="{string}"            from="{string}"            mesh="{string}"            to="{string}"            initialize="{boolean}(default:'0')"/>

      </coupling-scheme:serial-explicit>

      <!-- TAG coupling-scheme:parallel-explicit
                              Explicit coupling scheme according to conventional parallel staggered procedure (CPS).
               (can occur 0..* times) -->
            <coupling-scheme:parallel-explicit>

         <!-- TAG max-time
                  (can occur 0..1 times)
                            ATTR value:  -->
                  <max-time            value="{float}"/>

         <!-- TAG max-timesteps
                  (can occur 0..1 times)
                            ATTR value:  -->
                  <max-timesteps            value="{integer}"/>

         <!-- TAG timestep-length
                  (can occur 1 times)
                            ATTR value: 
                            ATTR valid-digits: 
                            ATTR method:  -->
                  <timestep-length            value="{float}(default:'-1')"            valid-digits="{integer}(default:'10')"            method="{string:'fixed' or 'first-participant'}(default:'fixed')"/>

         <!-- TAG participants
                  (can occur 1 times)
                            ATTR first: 
                            ATTR second:  -->
                  <participants            first="{string}"            second="{string}"/>

         <!-- TAG exchange
                  (can occur 1..* times)
                            ATTR data: 
                            ATTR from: 
                            ATTR mesh: 
                            ATTR to: 
                            ATTR initialize:  -->
                  <exchange            data="{string}"            from="{string}"            mesh="{string}"            to="{string}"            initialize="{boolean}(default:'0')"/>

      </coupling-scheme:parallel-explicit>

      <!-- TAG coupling-scheme:serial-implicit
                              Implicit coupling scheme according to block Gauss-Seidel iterations (S-System). Improved implicit iterations are achieved by using a post-processing (recommended!).
               (can occur 0..* times) -->
            <coupling-scheme:serial-implicit>

         <!-- TAG max-time
                  (can occur 0..1 times)
                            ATTR value:  -->
                  <max-time            value="{float}"/>

         <!-- TAG max-timesteps
                  (can occur 0..1 times)
                            ATTR value:  -->
                  <max-timesteps            value="{integer}"/>

         <!-- TAG timestep-length
                  (can occur 1 times)
                            ATTR value: 
                            ATTR valid-digits: 
                            ATTR method:  -->
                  <timestep-length            value="{float}(default:'-1')"            valid-digits="{integer}(default:'10')"            method="{string:'fixed' or 'first-participant'}(default:'fixed')"/>

         <!-- TAG participants
                  (can occur 1 times)
                            ATTR first: 
                            ATTR second:  -->
                  <participants            first="{string}"            second="{string}"/>

         <!-- TAG exchange
                  (can occur 1..* times)
                            ATTR data: 
                            ATTR from: 
                            ATTR mesh: 
                            ATTR to: 
                            ATTR initialize:  -->
                  <exchange            data="{string}"            from="{string}"            mesh="{string}"            to="{string}"            initialize="{boolean}(default:'0')"/>

         <!-- TAG post-processing:constant
                  (can occur 0..1 times) -->
                  <post-processing:constant>

            <!-- TAG relaxation
                     (can occur 1 times)
                                  ATTR value:  -->
                        <relaxation               value="{float}"/>

         </post-processing:constant>

         <!-- TAG post-processing:aitken
                  (can occur 0..1 times) -->
                  <post-processing:aitken>

            <!-- TAG initial-relaxation
                     (can occur 1 times)
                                  ATTR value: 
                                  ATTR enforce:  -->
                        <initial-relaxation               value="{float}"               enforce="{boolean}(default:'0')"/>

            <!-- TAG data
                     (can occur 1..* times)
                                  ATTR mesh: 
                                  ATTR name:  -->
                        <data               mesh="{string}"               name="{string}"/>

         </post-processing:aitken>

         <!-- TAG post-processing:hierarchical-aitken
                  (can occur 0..1 times) -->
                  <post-processing:hierarchical-aitken>

            <!-- TAG initial-relaxation
                     (can occur 1 times)
                                  ATTR value: 
                                  ATTR enforce:  -->
                        <initial-relaxation               value="{float}"               enforce="{boolean}(default:'0')"/>

            <!-- TAG data
                     (can occur 1..* times)
                                  ATTR mesh: 
                                  ATTR name:  -->
                        <data               mesh="{string}"               name="{string}"/>

         </post-processing:hierarchical-aitken>

         <!-- TAG post-processing:IQN-ILS
                  (can occur 0..1 times) -->
                  <post-processing:IQN-ILS>

            <!-- TAG initial-relaxation
                     (can occur 1 times)
                                  ATTR value: 
                                  ATTR enforce:  -->
                        <initial-relaxation               value="{float}"               enforce="{boolean}(default:'0')"/>

            <!-- TAG max-used-iterations
                     (can occur 1 times)
                                  ATTR value:  -->
                        <max-used-iterations               value="{integer}"/>

            <!-- TAG timesteps-reused
                     (can occur 1 times)
                                  ATTR value:  -->
                        <timesteps-reused               value="{integer}"/>

            <!-- TAG data
                     (can occur 1..* times)
                                  ATTR scaling: To improve the performance of a parallel or a multi coupling schemes, data values can be manually scaled. We recommend, however, to use an automatic scaling via a preconditioner.
                                  ATTR mesh: 
                                  ATTR name:  -->
                        <data               scaling="{float}(default:'1')"               mesh="{string}"               name="{string}"/>

            <!-- TAG filter
                                          Type of filtering technique that is used to maintain good conditioning in the least-squares system. Possible filters:   QR1-filter: updateQR-dec with (relative) test R(i,i) < eps *||R||   QR1_absolute-filter: updateQR-dec with (absolute) test R(i,i) < eps|   QR2-filter: en-block QR-dec with test |v_orth| < eps * |v| Please note that a QR1 is based on Given's rotations whereas QR2 uses modified Gram-Schmidt. This can give different results even when no columns are filtered out.
                     (can occur 0..1 times)
                                  ATTR limit: 
                                  ATTR type:  -->
                        <filter               limit="{float}(default:'1e-16')"               type="{string:'QR1' or 'QR1-absolute' or 'QR2'}"/>

            <!-- TAG preconditioner
                     (can occur 0..1 times)
                                  ATTR freeze-after: After the given number of time steps, the preconditioner weights are freezed and the preconditioner acts like a constant preconditioner.
                                  ATTR type: To improve the performance of a parallel or a multi coupling schemes a preconditioner can be applied. A constant preconditioner scales every post-processing data by a constant value, which you can define as an attribute of data.  A value preconditioner scales every post-processing data by the norm of the data in the previous timestep. A residual preconditioner scales every post-processing data by the current residual. A residual-sum preconditioner scales every post-processing data by the sum of the residuals from the current timestep. -->
                        <preconditioner               freeze-after="{integer}(default:'-1')"               type="{string:'constant' or 'value' or 'residual' or 'residual-sum'}"/>

         </post-processing:IQN-ILS>

         <!-- TAG post-processing:IQN-IMVJ
                  (can occur 0..1 times)
                            ATTR always-build-jacobian: If set to true, the IMVJ will set up the Jacobian matrix in each coupling iteration, which is inefficient. If set to false (or not set) the Jacobian is only build in the last iteration and the updates are computed using (relatively) cheap MATVEC products. -->
                  <post-processing:IQN-IMVJ            always-build-jacobian="{boolean}(default:'0')">

            <!-- TAG initial-relaxation
                     (can occur 1 times)
                                  ATTR value: 
                                  ATTR enforce:  -->
                        <initial-relaxation               value="{float}"               enforce="{boolean}(default:'0')"/>

            <!-- TAG imvj-restart-mode
                                          Type of IMVJ restart mode that is used   no-restart: IMVJ runs in normal mode with explicit representation of Jacobian   RS-ZERO:    IMVJ runs in restart mode. After M time steps all Jacobain information is dropped, restart with no information   RS-LS:      IMVJ runs in restart mode. After M time steps a IQN-LS like approximation for the initial guess of the Jacobian is computed.   RS-SVD:     IMVJ runs in restart mode. After M time steps a truncated SVD of the Jacobian is updated.   RS-SLIDE:   IMVJ runs in sliding window restart mode. 
                     (can occur 0..1 times)
                                  ATTR truncation-threshold: If IMVJ restart-mode=RS-SVD, the truncation threshold for the updated SVD can be set.
                                  ATTR chunk-size: Specifies the number of time steps M after which the IMVJ restarts, if run in restart-mode. Defaul value is M=8.
                                  ATTR reused-timesteps-at-restart: If IMVJ restart-mode=RS-LS, the number of reused time steps at restart can be specified.
                                  ATTR type:  -->
                        <imvj-restart-mode               truncation-threshold="{float}(default:'0.0001')"               chunk-size="{integer}(default:'8')"               reused-timesteps-at-restart="{integer}(default:'8')"               type="{string:'no-restart' or 'RS-0' or 'RS-LS' or 'RS-SVD' or 'RS-SLIDE'}(default:'RS-SVD')"/>

            <!-- TAG max-used-iterations
                     (can occur 1 times)
                                  ATTR value:  -->
                        <max-used-iterations               value="{integer}"/>

            <!-- TAG timesteps-reused
                     (can occur 1 times)
                                  ATTR value:  -->
                        <timesteps-reused               value="{integer}"/>

            <!-- TAG data
                     (can occur 1..* times)
                                  ATTR scaling: To improve the performance of a parallel or a multi coupling schemes, data values can be manually scaled. We recommend, however, to use an automatic scaling via a preconditioner.
                                  ATTR mesh: 
                                  ATTR name:  -->
                        <data               scaling="{float}(default:'1')"               mesh="{string}"               name="{string}"/>

            <!-- TAG filter
                                          Type of filtering technique that is used to maintain good conditioning in the least-squares system. Possible filters:   QR1-filter: updateQR-dec with (relative) test R(i,i) < eps *||R||   QR1_absolute-filter: updateQR-dec with (absolute) test R(i,i) < eps|   QR2-filter: en-block QR-dec with test |v_orth| < eps * |v| Please note that a QR1 is based on Given's rotations whereas QR2 uses modified Gram-Schmidt. This can give different results even when no columns are filtered out.
                     (can occur 0..1 times)
                                  ATTR limit: 
                                  ATTR type:  -->
                        <filter               limit="{float}(default:'1e-16')"               type="{string:'QR1' or 'QR1-absolute' or 'QR2'}"/>

            <!-- TAG preconditioner
                     (can occur 0..1 times)
                                  ATTR freeze-after: After the given number of time steps, the preconditioner weights are freezed and the preconditioner acts like a constant preconditioner.
                                  ATTR type: To improve the performance of a parallel or a multi coupling schemes a preconditioner can be applied. A constant preconditioner scales every post-processing data by a constant value, which you can define as an attribute of data.  A value preconditioner scales every post-processing data by the norm of the data in the previous timestep. A residual preconditioner scales every post-processing data by the current residual. A residual-sum preconditioner scales every post-processing data by the sum of the residuals from the current timestep. -->
                        <preconditioner               freeze-after="{integer}(default:'-1')"               type="{string:'constant' or 'value' or 'residual' or 'residual-sum'}"/>

         </post-processing:IQN-IMVJ>

         <!-- TAG post-processing:MM
                  (can occur 0..1 times) -->
                  <post-processing:MM>

            <!-- TAG post-processing:constant
                     (can occur 0..1 times) -->
                        <post-processing:constant>

               <!-- TAG relaxation
                        (can occur 1 times)
                                        ATTR value:  -->
                              <relaxation                  value="{float}"/>

            </post-processing:constant>

            <!-- TAG post-processing:aitken
                     (can occur 0..1 times) -->
                        <post-processing:aitken>

               <!-- TAG initial-relaxation
                        (can occur 1 times)
                                        ATTR value: 
                                        ATTR enforce:  -->
                              <initial-relaxation                  value="{float}"                  enforce="{boolean}(default:'0')"/>

               <!-- TAG data
                        (can occur 1..* times)
                                        ATTR mesh: 
                                        ATTR name:  -->
                              <data                  mesh="{string}"                  name="{string}"/>

            </post-processing:aitken>

            <!-- TAG post-processing:hierarchical-aitken
                     (can occur 0..1 times) -->
                        <post-processing:hierarchical-aitken>

               <!-- TAG initial-relaxation
                        (can occur 1 times)
                                        ATTR value: 
                                        ATTR enforce:  -->
                              <initial-relaxation                  value="{float}"                  enforce="{boolean}(default:'0')"/>

               <!-- TAG data
                        (can occur 1..* times)
                                        ATTR mesh: 
                                        ATTR name:  -->
                              <data                  mesh="{string}"                  name="{string}"/>

            </post-processing:hierarchical-aitken>

            <!-- TAG post-processing:IQN-ILS
                     (can occur 0..1 times) -->
                        <post-processing:IQN-ILS>

               <!-- TAG initial-relaxation
                        (can occur 1 times)
                                        ATTR value: 
                                        ATTR enforce:  -->
                              <initial-relaxation                  value="{float}"                  enforce="{boolean}(default:'0')"/>

               <!-- TAG max-used-iterations
                        (can occur 1 times)
                                        ATTR value:  -->
                              <max-used-iterations                  value="{integer}"/>

               <!-- TAG timesteps-reused
                        (can occur 1 times)
                                        ATTR value:  -->
                              <timesteps-reused                  value="{integer}"/>

               <!-- TAG data
                        (can occur 1..* times)
                                        ATTR scaling: To improve the performance of a parallel or a multi coupling schemes, data values can be manually scaled. We recommend, however, to use an automatic scaling via a preconditioner.
                                        ATTR mesh: 
                                        ATTR name:  -->
                              <data                  scaling="{float}(default:'1')"                  mesh="{string}"                  name="{string}"/>

               <!-- TAG filter
                                                Type of filtering technique that is used to maintain good conditioning in the least-squares system. Possible filters:   QR1-filter: updateQR-dec with (relative) test R(i,i) < eps *||R||   QR1_absolute-filter: updateQR-dec with (absolute) test R(i,i) < eps|   QR2-filter: en-block QR-dec with test |v_orth| < eps * |v| Please note that a QR1 is based on Given's rotations whereas QR2 uses modified Gram-Schmidt. This can give different results even when no columns are filtered out.
                        (can occur 0..1 times)
                                        ATTR limit: 
                                        ATTR type:  -->
                              <filter                  limit="{float}(default:'1e-16')"                  type="{string:'QR1' or 'QR1-absolute' or 'QR2'}"/>

               <!-- TAG preconditioner
                        (can occur 0..1 times)
                                        ATTR freeze-after: After the given number of time steps, the preconditioner weights are freezed and the preconditioner acts like a constant preconditioner.
                                        ATTR type: To improve the performance of a parallel or a multi coupling schemes a preconditioner can be applied. A constant preconditioner scales every post-processing data by a constant value, which you can define as an attribute of data.  A value preconditioner scales every post-processing data by the norm of the data in the previous timestep. A residual preconditioner scales every post-processing data by the current residual. A residual-sum preconditioner scales every post-processing data by the sum of the residuals from the current timestep. -->
                              <preconditioner                  freeze-after="{integer}(default:'-1')"                  type="{string:'constant' or 'value' or 'residual' or 'residual-sum'}"/>

            </post-processing:IQN-ILS>

            <!-- TAG post-processing:IQN-IMVJ
                     (can occur 0..1 times)
                                  ATTR always-build-jacobian: If set to true, the IMVJ will set up the Jacobian matrix in each coupling iteration, which is inefficient. If set to false (or not set) the Jacobian is only build in the last iteration and the updates are computed using (relatively) cheap MATVEC products. -->
                        <post-processing:IQN-IMVJ               always-build-jacobian="{boolean}(default:'0')">

               <!-- TAG initial-relaxation
                        (can occur 1 times)
                                        ATTR value: 
                                        ATTR enforce:  -->
                              <initial-relaxation                  value="{float}"                  enforce="{boolean}(default:'0')"/>

               <!-- TAG imvj-restart-mode
                                                Type of IMVJ restart mode that is used   no-restart: IMVJ runs in normal mode with explicit representation of Jacobian   RS-ZERO:    IMVJ runs in restart mode. After M time steps all Jacobain information is dropped, restart with no information   RS-LS:      IMVJ runs in restart mode. After M time steps a IQN-LS like approximation for the initial guess of the Jacobian is computed.   RS-SVD:     IMVJ runs in restart mode. After M time steps a truncated SVD of the Jacobian is updated.   RS-SLIDE:   IMVJ runs in sliding window restart mode. 
                        (can occur 0..1 times)
                                        ATTR truncation-threshold: If IMVJ restart-mode=RS-SVD, the truncation threshold for the updated SVD can be set.
                                        ATTR chunk-size: Specifies the number of time steps M after which the IMVJ restarts, if run in restart-mode. Defaul value is M=8.
                                        ATTR reused-timesteps-at-restart: If IMVJ restart-mode=RS-LS, the number of reused time steps at restart can be specified.
                                        ATTR type:  -->
                              <imvj-restart-mode                  truncation-threshold="{float}(default:'0.0001')"                  chunk-size="{integer}(default:'8')"                  reused-timesteps-at-restart="{integer}(default:'8')"                  type="{string:'no-restart' or 'RS-0' or 'RS-LS' or 'RS-SVD' or 'RS-SLIDE'}(default:'RS-SVD')"/>

               <!-- TAG max-used-iterations
                        (can occur 1 times)
                                        ATTR value:  -->
                              <max-used-iterations                  value="{integer}"/>

               <!-- TAG timesteps-reused
                        (can occur 1 times)
                                        ATTR value:  -->
                              <timesteps-reused                  value="{integer}"/>

               <!-- TAG data
                        (can occur 1..* times)
                                        ATTR scaling: To improve the performance of a parallel or a multi coupling schemes, data values can be manually scaled. We recommend, however, to use an automatic scaling via a preconditioner.
                                        ATTR mesh: 
                                        ATTR name:  -->
                              <data                  scaling="{float}(default:'1')"                  mesh="{string}"                  name="{string}"/>

               <!-- TAG filter
                                                Type of filtering technique that is used to maintain good conditioning in the least-squares system. Possible filters:   QR1-filter: updateQR-dec with (relative) test R(i,i) < eps *||R||   QR1_absolute-filter: updateQR-dec with (absolute) test R(i,i) < eps|   QR2-filter: en-block QR-dec with test |v_orth| < eps * |v| Please note that a QR1 is based on Given's rotations whereas QR2 uses modified Gram-Schmidt. This can give different results even when no columns are filtered out.
                        (can occur 0..1 times)
                                        ATTR limit: 
                                        ATTR type:  -->
                              <filter                  limit="{float}(default:'1e-16')"                  type="{string:'QR1' or 'QR1-absolute' or 'QR2'}"/>

               <!-- TAG preconditioner
                        (can occur 0..1 times)
                                        ATTR freeze-after: After the given number of time steps, the preconditioner weights are freezed and the preconditioner acts like a constant preconditioner.
                                        ATTR type: To improve the performance of a parallel or a multi coupling schemes a preconditioner can be applied. A constant preconditioner scales every post-processing data by a constant value, which you can define as an attribute of data.  A value preconditioner scales every post-processing data by the norm of the data in the previous timestep. A residual preconditioner scales every post-processing data by the current residual. A residual-sum preconditioner scales every post-processing data by the sum of the residuals from the current timestep. -->
                              <preconditioner                  freeze-after="{integer}(default:'-1')"                  type="{string:'constant' or 'value' or 'residual' or 'residual-sum'}"/>

            </post-processing:IQN-IMVJ>

            <!-- TAG post-processing:broyden
                     (can occur 0..1 times) -->
                        <post-processing:broyden>

               <!-- TAG initial-relaxation
                        (can occur 1 times)
                                        ATTR value: 
                                        ATTR enforce:  -->
                              <initial-relaxation                  value="{float}"                  enforce="{boolean}(default:'0')"/>

               <!-- TAG max-used-iterations
                        (can occur 1 times)
                                        ATTR value:  -->
                              <max-used-iterations                  value="{integer}"/>

               <!-- TAG timesteps-reused
                        (can occur 1 times)
                                        ATTR value:  -->
                              <timesteps-reused                  value="{integer}"/>

               <!-- TAG data
                        (can occur 1..* times)
                                        ATTR scaling: To improve the performance of a parallel or a multi coupling schemes, data values can be manually scaled. We recommend, however, to use an automatic scaling via a preconditioner.
                                        ATTR mesh: 
                                        ATTR name:  -->
                              <data                  scaling="{float}(default:'1')"                  mesh="{string}"                  name="{string}"/>

            </post-processing:broyden>

            <!-- TAG estimate-jacobian
                     (can occur 0..1 times)
                                  ATTR value: If manifold mapping is used as post-processing one can switch between explicit estimation and updating of the Jacobian (multi-vector method) and a matrix free computation. The default is matrix free. -->
                        <estimate-jacobian               value="{boolean}"/>

            <!-- TAG max-used-iterations
                     (can occur 1 times)
                                  ATTR value:  -->
                        <max-used-iterations               value="{integer}"/>

            <!-- TAG timesteps-reused
                     (can occur 1 times)
                                  ATTR value:  -->
                        <timesteps-reused               value="{integer}"/>

            <!-- TAG data
                     (can occur 1..* times)
                                  ATTR scaling: To improve the performance of a parallel or a multi coupling schemes, data values can be manually scaled. We recommend, however, to use an automatic scaling via a preconditioner.
                                  ATTR mesh: 
                                  ATTR name:  -->
                        <data               scaling="{float}(default:'1')"               mesh="{string}"               name="{string}"/>

            <!-- TAG filter
                                          Type of filtering technique that is used to maintain good conditioning in the least-squares system. Possible filters:   QR1-filter: updateQR-dec with (relative) test R(i,i) < eps *||R||   QR1_absolute-filter: updateQR-dec with (absolute) test R(i,i) < eps|   QR2-filter: en-block QR-dec with test |v_orth| < eps * |v| Please note that a QR1 is based on Given's rotations whereas QR2 uses modified Gram-Schmidt. This can give different results even when no columns are filtered out.
                     (can occur 0..1 times)
                                  ATTR limit: 
                                  ATTR type:  -->
                        <filter               limit="{float}(default:'1e-16')"               type="{string:'QR1' or 'QR1-absolute' or 'QR2'}"/>

            <!-- TAG preconditioner
                     (can occur 0..1 times)
                                  ATTR freeze-after: After the given number of time steps, the preconditioner weights are freezed and the preconditioner acts like a constant preconditioner.
                                  ATTR type: To improve the performance of a parallel or a multi coupling schemes a preconditioner can be applied. A constant preconditioner scales every post-processing data by a constant value, which you can define as an attribute of data.  A value preconditioner scales every post-processing data by the norm of the data in the previous timestep. A residual preconditioner scales every post-processing data by the current residual. A residual-sum preconditioner scales every post-processing data by the sum of the residuals from the current timestep. -->
                        <preconditioner               freeze-after="{integer}(default:'-1')"               type="{string:'constant' or 'value' or 'residual' or 'residual-sum'}"/>

         </post-processing:MM>

         <!-- TAG post-processing:broyden
                  (can occur 0..1 times) -->
                  <post-processing:broyden>

            <!-- TAG initial-relaxation
                     (can occur 1 times)
                                  ATTR value: 
                                  ATTR enforce:  -->
                        <initial-relaxation               value="{float}"               enforce="{boolean}(default:'0')"/>

            <!-- TAG max-used-iterations
                     (can occur 1 times)
                                  ATTR value:  -->
                        <max-used-iterations               value="{integer}"/>

            <!-- TAG timesteps-reused
                     (can occur 1 times)
                                  ATTR value:  -->
                        <timesteps-reused               value="{integer}"/>

            <!-- TAG data
                     (can occur 1..* times)
                                  ATTR scaling: To improve the performance of a parallel or a multi coupling schemes, data values can be manually scaled. We recommend, however, to use an automatic scaling via a preconditioner.
                                  ATTR mesh: 
                                  ATTR name:  -->
                        <data               scaling="{float}(default:'1')"               mesh="{string}"               name="{string}"/>

         </post-processing:broyden>

         <!-- TAG absolute-convergence-measure
                  (can occur 0..* times)
                            ATTR limit: 
                            ATTR level: For multi-level based coupling schemes: Indicates the coarseness level of the associated coupling data for this convergence measure.
                            ATTR data: Data to be measured.
                            ATTR mesh: Mesh holding the data.
                            ATTR suffices: If true, suffices to lead to convergence. -->
                  <absolute-convergence-measure            limit="{float}"            level="{integer}(default:'0')"            data="{string}"            mesh="{string}"            suffices="{boolean}(default:'0')"/>

         <!-- TAG relative-convergence-measure
                  (can occur 0..* times)
                            ATTR limit: 
                            ATTR level: For multi-level based coupling schemes: Indicates the coarseness level of the associated coupling data for this convergence measure.
                            ATTR data: Data to be measured.
                            ATTR mesh: Mesh holding the data.
                            ATTR suffices: If true, suffices to lead to convergence. -->
                  <relative-convergence-measure            limit="{float}"            level="{integer}(default:'0')"            data="{string}"            mesh="{string}"            suffices="{boolean}(default:'0')"/>

         <!-- TAG residual-relative-convergence-measure
                  (can occur 0..* times)
                            ATTR limit: 
                            ATTR level: For multi-level based coupling schemes: Indicates the coarseness level of the associated coupling data for this convergence measure.
                            ATTR data: Data to be measured.
                            ATTR mesh: Mesh holding the data.
                            ATTR suffices: If true, suffices to lead to convergence. -->
                  <residual-relative-convergence-measure            limit="{float}"            level="{integer}(default:'0')"            data="{string}"            mesh="{string}"            suffices="{boolean}(default:'0')"/>

         <!-- TAG min-iteration-convergence-measure
                  (can occur 0..* times)
                            ATTR level: For multi-level based coupling schemes: Indicates the coarseness level of the associated coupling data for this convergence measure.
                            ATTR min-iterations: 
                            ATTR data: Data to be measured.
                            ATTR mesh: Mesh holding the data.
                            ATTR suffices: If true, suffices to lead to convergence. -->
                  <min-iteration-convergence-measure            level="{integer}(default:'0')"            min-iterations="{integer}"            data="{string}"            mesh="{string}"            suffices="{boolean}(default:'0')"/>

         <!-- TAG max-iterations
                  (can occur 0..1 times)
                            ATTR value:  -->
                  <max-iterations            value="{integer}"/>

         <!-- TAG extrapolation-order
                                    Sets order of predictor of interface values for first participant.
                  (can occur 0..1 times)
                            ATTR value:  -->
                  <extrapolation-order            value="{integer}"/>

      </coupling-scheme:serial-implicit>

      <!-- TAG coupling-scheme:parallel-implicit
                              Parallel Implicit coupling scheme according to block Jacobi iterations (V-System). Improved implicit iterations are achieved by using a post-processing (recommended!).
               (can occur 0..* times) -->
            <coupling-scheme:parallel-implicit>

         <!-- TAG max-time
                  (can occur 0..1 times)
                            ATTR value:  -->
                  <max-time            value="{float}"/>

         <!-- TAG max-timesteps
                  (can occur 0..1 times)
                            ATTR value:  -->
                  <max-timesteps            value="{integer}"/>

         <!-- TAG timestep-length
                  (can occur 1 times)
                            ATTR value: 
                            ATTR valid-digits: 
                            ATTR method:  -->
                  <timestep-length            value="{float}(default:'-1')"            valid-digits="{integer}(default:'10')"            method="{string:'fixed' or 'first-participant'}(default:'fixed')"/>

         <!-- TAG participants
                  (can occur 1 times)
                            ATTR first: 
                            ATTR second:  -->
                  <participants            first="{string}"            second="{string}"/>

         <!-- TAG exchange
                  (can occur 1..* times)
                            ATTR data: 
                            ATTR from: 
                            ATTR mesh: 
                            ATTR to: 
                            ATTR initialize:  -->
                  <exchange            data="{string}"            from="{string}"            mesh="{string}"            to="{string}"            initialize="{boolean}(default:'0')"/>

         <!-- TAG post-processing:constant
                  (can occur 0..1 times) -->
                  <post-processing:constant>

            <!-- TAG relaxation
                     (can occur 1 times)
                                  ATTR value:  -->
                        <relaxation               value="{float}"/>

         </post-processing:constant>

         <!-- TAG post-processing:aitken
                  (can occur 0..1 times) -->
                  <post-processing:aitken>

            <!-- TAG initial-relaxation
                     (can occur 1 times)
                                  ATTR value: 
                                  ATTR enforce:  -->
                        <initial-relaxation               value="{float}"               enforce="{boolean}(default:'0')"/>

            <!-- TAG data
                     (can occur 1..* times)
                                  ATTR mesh: 
                                  ATTR name:  -->
                        <data               mesh="{string}"               name="{string}"/>

         </post-processing:aitken>

         <!-- TAG post-processing:hierarchical-aitken
                  (can occur 0..1 times) -->
                  <post-processing:hierarchical-aitken>

            <!-- TAG initial-relaxation
                     (can occur 1 times)
                                  ATTR value: 
                                  ATTR enforce:  -->
                        <initial-relaxation               value="{float}"               enforce="{boolean}(default:'0')"/>

            <!-- TAG data
                     (can occur 1..* times)
                                  ATTR mesh: 
                                  ATTR name:  -->
                        <data               mesh="{string}"               name="{string}"/>

         </post-processing:hierarchical-aitken>

         <!-- TAG post-processing:IQN-ILS
                  (can occur 0..1 times) -->
                  <post-processing:IQN-ILS>

            <!-- TAG initial-relaxation
                     (can occur 1 times)
                                  ATTR value: 
                                  ATTR enforce:  -->
                        <initial-relaxation               value="{float}"               enforce="{boolean}(default:'0')"/>

            <!-- TAG max-used-iterations
                     (can occur 1 times)
                                  ATTR value:  -->
                        <max-used-iterations               value="{integer}"/>

            <!-- TAG timesteps-reused
                     (can occur 1 times)
                                  ATTR value:  -->
                        <timesteps-reused               value="{integer}"/>

            <!-- TAG data
                     (can occur 1..* times)
                                  ATTR scaling: To improve the performance of a parallel or a multi coupling schemes, data values can be manually scaled. We recommend, however, to use an automatic scaling via a preconditioner.
                                  ATTR mesh: 
                                  ATTR name:  -->
                        <data               scaling="{float}(default:'1')"               mesh="{string}"               name="{string}"/>

            <!-- TAG filter
                                          Type of filtering technique that is used to maintain good conditioning in the least-squares system. Possible filters:   QR1-filter: updateQR-dec with (relative) test R(i,i) < eps *||R||   QR1_absolute-filter: updateQR-dec with (absolute) test R(i,i) < eps|   QR2-filter: en-block QR-dec with test |v_orth| < eps * |v| Please note that a QR1 is based on Given's rotations whereas QR2 uses modified Gram-Schmidt. This can give different results even when no columns are filtered out.
                     (can occur 0..1 times)
                                  ATTR limit: 
                                  ATTR type:  -->
                        <filter               limit="{float}(default:'1e-16')"               type="{string:'QR1' or 'QR1-absolute' or 'QR2'}"/>

            <!-- TAG preconditioner
                     (can occur 0..1 times)
                                  ATTR freeze-after: After the given number of time steps, the preconditioner weights are freezed and the preconditioner acts like a constant preconditioner.
                                  ATTR type: To improve the performance of a parallel or a multi coupling schemes a preconditioner can be applied. A constant preconditioner scales every post-processing data by a constant value, which you can define as an attribute of data.  A value preconditioner scales every post-processing data by the norm of the data in the previous timestep. A residual preconditioner scales every post-processing data by the current residual. A residual-sum preconditioner scales every post-processing data by the sum of the residuals from the current timestep. -->
                        <preconditioner               freeze-after="{integer}(default:'-1')"               type="{string:'constant' or 'value' or 'residual' or 'residual-sum'}"/>

         </post-processing:IQN-ILS>

         <!-- TAG post-processing:IQN-IMVJ
                  (can occur 0..1 times)
                            ATTR always-build-jacobian: If set to true, the IMVJ will set up the Jacobian matrix in each coupling iteration, which is inefficient. If set to false (or not set) the Jacobian is only build in the last iteration and the updates are computed using (relatively) cheap MATVEC products. -->
                  <post-processing:IQN-IMVJ            always-build-jacobian="{boolean}(default:'0')">

            <!-- TAG initial-relaxation
                     (can occur 1 times)
                                  ATTR value: 
                                  ATTR enforce:  -->
                        <initial-relaxation               value="{float}"               enforce="{boolean}(default:'0')"/>

            <!-- TAG imvj-restart-mode
                                          Type of IMVJ restart mode that is used   no-restart: IMVJ runs in normal mode with explicit representation of Jacobian   RS-ZERO:    IMVJ runs in restart mode. After M time steps all Jacobain information is dropped, restart with no information   RS-LS:      IMVJ runs in restart mode. After M time steps a IQN-LS like approximation for the initial guess of the Jacobian is computed.   RS-SVD:     IMVJ runs in restart mode. After M time steps a truncated SVD of the Jacobian is updated.   RS-SLIDE:   IMVJ runs in sliding window restart mode. 
                     (can occur 0..1 times)
                                  ATTR truncation-threshold: If IMVJ restart-mode=RS-SVD, the truncation threshold for the updated SVD can be set.
                                  ATTR chunk-size: Specifies the number of time steps M after which the IMVJ restarts, if run in restart-mode. Defaul value is M=8.
                                  ATTR reused-timesteps-at-restart: If IMVJ restart-mode=RS-LS, the number of reused time steps at restart can be specified.
                                  ATTR type:  -->
                        <imvj-restart-mode               truncation-threshold="{float}(default:'0.0001')"               chunk-size="{integer}(default:'8')"               reused-timesteps-at-restart="{integer}(default:'8')"               type="{string:'no-restart' or 'RS-0' or 'RS-LS' or 'RS-SVD' or 'RS-SLIDE'}(default:'RS-SVD')"/>

            <!-- TAG max-used-iterations
                     (can occur 1 times)
                                  ATTR value:  -->
                        <max-used-iterations               value="{integer}"/>

            <!-- TAG timesteps-reused
                     (can occur 1 times)
                                  ATTR value:  -->
                        <timesteps-reused               value="{integer}"/>

            <!-- TAG data
                     (can occur 1..* times)
                                  ATTR scaling: To improve the performance of a parallel or a multi coupling schemes, data values can be manually scaled. We recommend, however, to use an automatic scaling via a preconditioner.
                                  ATTR mesh: 
                                  ATTR name:  -->
                        <data               scaling="{float}(default:'1')"               mesh="{string}"               name="{string}"/>

            <!-- TAG filter
                                          Type of filtering technique that is used to maintain good conditioning in the least-squares system. Possible filters:   QR1-filter: updateQR-dec with (relative) test R(i,i) < eps *||R||   QR1_absolute-filter: updateQR-dec with (absolute) test R(i,i) < eps|   QR2-filter: en-block QR-dec with test |v_orth| < eps * |v| Please note that a QR1 is based on Given's rotations whereas QR2 uses modified Gram-Schmidt. This can give different results even when no columns are filtered out.
                     (can occur 0..1 times)
                                  ATTR limit: 
                                  ATTR type:  -->
                        <filter               limit="{float}(default:'1e-16')"               type="{string:'QR1' or 'QR1-absolute' or 'QR2'}"/>

            <!-- TAG preconditioner
                     (can occur 0..1 times)
                                  ATTR freeze-after: After the given number of time steps, the preconditioner weights are freezed and the preconditioner acts like a constant preconditioner.
                                  ATTR type: To improve the performance of a parallel or a multi coupling schemes a preconditioner can be applied. A constant preconditioner scales every post-processing data by a constant value, which you can define as an attribute of data.  A value preconditioner scales every post-processing data by the norm of the data in the previous timestep. A residual preconditioner scales every post-processing data by the current residual. A residual-sum preconditioner scales every post-processing data by the sum of the residuals from the current timestep. -->
                        <preconditioner               freeze-after="{integer}(default:'-1')"               type="{string:'constant' or 'value' or 'residual' or 'residual-sum'}"/>

         </post-processing:IQN-IMVJ>

         <!-- TAG post-processing:MM
                  (can occur 0..1 times) -->
                  <post-processing:MM>

            <!-- TAG post-processing:constant
                     (can occur 0..1 times) -->
                        <post-processing:constant>

               <!-- TAG relaxation
                        (can occur 1 times)
                                        ATTR value:  -->
                              <relaxation                  value="{float}"/>

            </post-processing:constant>

            <!-- TAG post-processing:aitken
                     (can occur 0..1 times) -->
                        <post-processing:aitken>

               <!-- TAG initial-relaxation
                        (can occur 1 times)
                                        ATTR value: 
                                        ATTR enforce:  -->
                              <initial-relaxation                  value="{float}"                  enforce="{boolean}(default:'0')"/>

               <!-- TAG data
                        (can occur 1..* times)
                                        ATTR mesh: 
                                        ATTR name:  -->
                              <data                  mesh="{string}"                  name="{string}"/>

            </post-processing:aitken>

            <!-- TAG post-processing:hierarchical-aitken
                     (can occur 0..1 times) -->
                        <post-processing:hierarchical-aitken>

               <!-- TAG initial-relaxation
                        (can occur 1 times)
                                        ATTR value: 
                                        ATTR enforce:  -->
                              <initial-relaxation                  value="{float}"                  enforce="{boolean}(default:'0')"/>

               <!-- TAG data
                        (can occur 1..* times)
                                        ATTR mesh: 
                                        ATTR name:  -->
                              <data                  mesh="{string}"                  name="{string}"/>

            </post-processing:hierarchical-aitken>

            <!-- TAG post-processing:IQN-ILS
                     (can occur 0..1 times) -->
                        <post-processing:IQN-ILS>

               <!-- TAG initial-relaxation
                        (can occur 1 times)
                                        ATTR value: 
                                        ATTR enforce:  -->
                              <initial-relaxation                  value="{float}"                  enforce="{boolean}(default:'0')"/>

               <!-- TAG max-used-iterations
                        (can occur 1 times)
                                        ATTR value:  -->
                              <max-used-iterations                  value="{integer}"/>

               <!-- TAG timesteps-reused
                        (can occur 1 times)
                                        ATTR value:  -->
                              <timesteps-reused                  value="{integer}"/>

               <!-- TAG data
                        (can occur 1..* times)
                                        ATTR scaling: To improve the performance of a parallel or a multi coupling schemes, data values can be manually scaled. We recommend, however, to use an automatic scaling via a preconditioner.
                                        ATTR mesh: 
                                        ATTR name:  -->
                              <data                  scaling="{float}(default:'1')"                  mesh="{string}"                  name="{string}"/>

               <!-- TAG filter
                                                Type of filtering technique that is used to maintain good conditioning in the least-squares system. Possible filters:   QR1-filter: updateQR-dec with (relative) test R(i,i) < eps *||R||   QR1_absolute-filter: updateQR-dec with (absolute) test R(i,i) < eps|   QR2-filter: en-block QR-dec with test |v_orth| < eps * |v| Please note that a QR1 is based on Given's rotations whereas QR2 uses modified Gram-Schmidt. This can give different results even when no columns are filtered out.
                        (can occur 0..1 times)
                                        ATTR limit: 
                                        ATTR type:  -->
                              <filter                  limit="{float}(default:'1e-16')"                  type="{string:'QR1' or 'QR1-absolute' or 'QR2'}"/>

               <!-- TAG preconditioner
                        (can occur 0..1 times)
                                        ATTR freeze-after: After the given number of time steps, the preconditioner weights are freezed and the preconditioner acts like a constant preconditioner.
                                        ATTR type: To improve the performance of a parallel or a multi coupling schemes a preconditioner can be applied. A constant preconditioner scales every post-processing data by a constant value, which you can define as an attribute of data.  A value preconditioner scales every post-processing data by the norm of the data in the previous timestep. A residual preconditioner scales every post-processing data by the current residual. A residual-sum preconditioner scales every post-processing data by the sum of the residuals from the current timestep. -->
                              <preconditioner                  freeze-after="{integer}(default:'-1')"                  type="{string:'constant' or 'value' or 'residual' or 'residual-sum'}"/>

            </post-processing:IQN-ILS>

            <!-- TAG post-processing:IQN-IMVJ
                     (can occur 0..1 times)
                                  ATTR always-build-jacobian: If set to true, the IMVJ will set up the Jacobian matrix in each coupling iteration, which is inefficient. If set to false (or not set) the Jacobian is only build in the last iteration and the updates are computed using (relatively) cheap MATVEC products. -->
                        <post-processing:IQN-IMVJ               always-build-jacobian="{boolean}(default:'0')">

               <!-- TAG initial-relaxation
                        (can occur 1 times)
                                        ATTR value: 
                                        ATTR enforce:  -->
                              <initial-relaxation                  value="{float}"                  enforce="{boolean}(default:'0')"/>

               <!-- TAG imvj-restart-mode
                                                Type of IMVJ restart mode that is used   no-restart: IMVJ runs in normal mode with explicit representation of Jacobian   RS-ZERO:    IMVJ runs in restart mode. After M time steps all Jacobain information is dropped, restart with no information   RS-LS:      IMVJ runs in restart mode. After M time steps a IQN-LS like approximation for the initial guess of the Jacobian is computed.   RS-SVD:     IMVJ runs in restart mode. After M time steps a truncated SVD of the Jacobian is updated.   RS-SLIDE:   IMVJ runs in sliding window restart mode. 
                        (can occur 0..1 times)
                                        ATTR truncation-threshold: If IMVJ restart-mode=RS-SVD, the truncation threshold for the updated SVD can be set.
                                        ATTR chunk-size: Specifies the number of time steps M after which the IMVJ restarts, if run in restart-mode. Defaul value is M=8.
                                        ATTR reused-timesteps-at-restart: If IMVJ restart-mode=RS-LS, the number of reused time steps at restart can be specified.
                                        ATTR type:  -->
                              <imvj-restart-mode                  truncation-threshold="{float}(default:'0.0001')"                  chunk-size="{integer}(default:'8')"                  reused-timesteps-at-restart="{integer}(default:'8')"                  type="{string:'no-restart' or 'RS-0' or 'RS-LS' or 'RS-SVD' or 'RS-SLIDE'}(default:'RS-SVD')"/>

               <!-- TAG max-used-iterations
                        (can occur 1 times)
                                        ATTR value:  -->
                              <max-used-iterations                  value="{integer}"/>

               <!-- TAG timesteps-reused
                        (can occur 1 times)
                                        ATTR value:  -->
                              <timesteps-reused                  value="{integer}"/>

               <!-- TAG data
                        (can occur 1..* times)
                                        ATTR scaling: To improve the performance of a parallel or a multi coupling schemes, data values can be manually scaled. We recommend, however, to use an automatic scaling via a preconditioner.
                                        ATTR mesh: 
                                        ATTR name:  -->
                              <data                  scaling="{float}(default:'1')"                  mesh="{string}"                  name="{string}"/>

               <!-- TAG filter
                                                Type of filtering technique that is used to maintain good conditioning in the least-squares system. Possible filters:   QR1-filter: updateQR-dec with (relative) test R(i,i) < eps *||R||   QR1_absolute-filter: updateQR-dec with (absolute) test R(i,i) < eps|   QR2-filter: en-block QR-dec with test |v_orth| < eps * |v| Please note that a QR1 is based on Given's rotations whereas QR2 uses modified Gram-Schmidt. This can give different results even when no columns are filtered out.
                        (can occur 0..1 times)
                                        ATTR limit: 
                                        ATTR type:  -->
                              <filter                  limit="{float}(default:'1e-16')"                  type="{string:'QR1' or 'QR1-absolute' or 'QR2'}"/>

               <!-- TAG preconditioner
                        (can occur 0..1 times)
                                        ATTR freeze-after: After the given number of time steps, the preconditioner weights are freezed and the preconditioner acts like a constant preconditioner.
                                        ATTR type: To improve the performance of a parallel or a multi coupling schemes a preconditioner can be applied. A constant preconditioner scales every post-processing data by a constant value, which you can define as an attribute of data.  A value preconditioner scales every post-processing data by the norm of the data in the previous timestep. A residual preconditioner scales every post-processing data by the current residual. A residual-sum preconditioner scales every post-processing data by the sum of the residuals from the current timestep. -->
                              <preconditioner                  freeze-after="{integer}(default:'-1')"                  type="{string:'constant' or 'value' or 'residual' or 'residual-sum'}"/>

            </post-processing:IQN-IMVJ>

            <!-- TAG post-processing:broyden
                     (can occur 0..1 times) -->
                        <post-processing:broyden>

               <!-- TAG initial-relaxation
                        (can occur 1 times)
                                        ATTR value: 
                                        ATTR enforce:  -->
                              <initial-relaxation                  value="{float}"                  enforce="{boolean}(default:'0')"/>

               <!-- TAG max-used-iterations
                        (can occur 1 times)
                                        ATTR value:  -->
                              <max-used-iterations                  value="{integer}"/>

               <!-- TAG timesteps-reused
                        (can occur 1 times)
                                        ATTR value:  -->
                              <timesteps-reused                  value="{integer}"/>

               <!-- TAG data
                        (can occur 1..* times)
                                        ATTR scaling: To improve the performance of a parallel or a multi coupling schemes, data values can be manually scaled. We recommend, however, to use an automatic scaling via a preconditioner.
                                        ATTR mesh: 
                                        ATTR name:  -->
                              <data                  scaling="{float}(default:'1')"                  mesh="{string}"                  name="{string}"/>

            </post-processing:broyden>

            <!-- TAG estimate-jacobian
                     (can occur 0..1 times)
                                  ATTR value: If manifold mapping is used as post-processing one can switch between explicit estimation and updating of the Jacobian (multi-vector method) and a matrix free computation. The default is matrix free. -->
                        <estimate-jacobian               value="{boolean}"/>

            <!-- TAG max-used-iterations
                     (can occur 1 times)
                                  ATTR value:  -->
                        <max-used-iterations               value="{integer}"/>

            <!-- TAG timesteps-reused
                     (can occur 1 times)
                                  ATTR value:  -->
                        <timesteps-reused               value="{integer}"/>

            <!-- TAG data
                     (can occur 1..* times)
                                  ATTR scaling: To improve the performance of a parallel or a multi coupling schemes, data values can be manually scaled. We recommend, however, to use an automatic scaling via a preconditioner.
                                  ATTR mesh: 
                                  ATTR name:  -->
                        <data               scaling="{float}(default:'1')"               mesh="{string}"               name="{string}"/>

            <!-- TAG filter
                                          Type of filtering technique that is used to maintain good conditioning in the least-squares system. Possible filters:   QR1-filter: updateQR-dec with (relative) test R(i,i) < eps *||R||   QR1_absolute-filter: updateQR-dec with (absolute) test R(i,i) < eps|   QR2-filter: en-block QR-dec with test |v_orth| < eps * |v| Please note that a QR1 is based on Given's rotations whereas QR2 uses modified Gram-Schmidt. This can give different results even when no columns are filtered out.
                     (can occur 0..1 times)
                                  ATTR limit: 
                                  ATTR type:  -->
                        <filter               limit="{float}(default:'1e-16')"               type="{string:'QR1' or 'QR1-absolute' or 'QR2'}"/>

            <!-- TAG preconditioner
                     (can occur 0..1 times)
                                  ATTR freeze-after: After the given number of time steps, the preconditioner weights are freezed and the preconditioner acts like a constant preconditioner.
                                  ATTR type: To improve the performance of a parallel or a multi coupling schemes a preconditioner can be applied. A constant preconditioner scales every post-processing data by a constant value, which you can define as an attribute of data.  A value preconditioner scales every post-processing data by the norm of the data in the previous timestep. A residual preconditioner scales every post-processing data by the current residual. A residual-sum preconditioner scales every post-processing data by the sum of the residuals from the current timestep. -->
                        <preconditioner               freeze-after="{integer}(default:'-1')"               type="{string:'constant' or 'value' or 'residual' or 'residual-sum'}"/>

         </post-processing:MM>

         <!-- TAG post-processing:broyden
                  (can occur 0..1 times) -->
                  <post-processing:broyden>

            <!-- TAG initial-relaxation
                     (can occur 1 times)
                                  ATTR value: 
                                  ATTR enforce:  -->
                        <initial-relaxation               value="{float}"               enforce="{boolean}(default:'0')"/>

            <!-- TAG max-used-iterations
                     (can occur 1 times)
                                  ATTR value:  -->
                        <max-used-iterations               value="{integer}"/>

            <!-- TAG timesteps-reused
                     (can occur 1 times)
                                  ATTR value:  -->
                        <timesteps-reused               value="{integer}"/>

            <!-- TAG data
                     (can occur 1..* times)
                                  ATTR scaling: To improve the performance of a parallel or a multi coupling schemes, data values can be manually scaled. We recommend, however, to use an automatic scaling via a preconditioner.
                                  ATTR mesh: 
                                  ATTR name:  -->
                        <data               scaling="{float}(default:'1')"               mesh="{string}"               name="{string}"/>

         </post-processing:broyden>

         <!-- TAG absolute-convergence-measure
                  (can occur 0..* times)
                            ATTR limit: 
                            ATTR level: For multi-level based coupling schemes: Indicates the coarseness level of the associated coupling data for this convergence measure.
                            ATTR data: Data to be measured.
                            ATTR mesh: Mesh holding the data.
                            ATTR suffices: If true, suffices to lead to convergence. -->
                  <absolute-convergence-measure            limit="{float}"            level="{integer}(default:'0')"            data="{string}"            mesh="{string}"            suffices="{boolean}(default:'0')"/>

         <!-- TAG relative-convergence-measure
                  (can occur 0..* times)
                            ATTR limit: 
                            ATTR level: For multi-level based coupling schemes: Indicates the coarseness level of the associated coupling data for this convergence measure.
                            ATTR data: Data to be measured.
                            ATTR mesh: Mesh holding the data.
                            ATTR suffices: If true, suffices to lead to convergence. -->
                  <relative-convergence-measure            limit="{float}"            level="{integer}(default:'0')"            data="{string}"            mesh="{string}"            suffices="{boolean}(default:'0')"/>

         <!-- TAG residual-relative-convergence-measure
                  (can occur 0..* times)
                            ATTR limit: 
                            ATTR level: For multi-level based coupling schemes: Indicates the coarseness level of the associated coupling data for this convergence measure.
                            ATTR data: Data to be measured.
                            ATTR mesh: Mesh holding the data.
                            ATTR suffices: If true, suffices to lead to convergence. -->
                  <residual-relative-convergence-measure            limit="{float}"            level="{integer}(default:'0')"            data="{string}"            mesh="{string}"            suffices="{boolean}(default:'0')"/>

         <!-- TAG min-iteration-convergence-measure
                  (can occur 0..* times)
                            ATTR level: For multi-level based coupling schemes: Indicates the coarseness level of the associated coupling data for this convergence measure.
                            ATTR min-iterations: 
                            ATTR data: Data to be measured.
                            ATTR mesh: Mesh holding the data.
                            ATTR suffices: If true, suffices to lead to convergence. -->
                  <min-iteration-convergence-measure            level="{integer}(default:'0')"            min-iterations="{integer}"            data="{string}"            mesh="{string}"            suffices="{boolean}(default:'0')"/>

         <!-- TAG max-iterations
                  (can occur 0..1 times)
                            ATTR value:  -->
                  <max-iterations            value="{integer}"/>

         <!-- TAG extrapolation-order
                                    Sets order of predictor of interface values for first participant.
                  (can occur 0..1 times)
                            ATTR value:  -->
                  <extrapolation-order            value="{integer}"/>

      </coupling-scheme:parallel-implicit>

      <!-- TAG coupling-scheme:multi
                              Multi coupling scheme according to block Jacobi iterations. Improved implicit iterations are achieved by using a post-processing (recommended!).
               (can occur 0..* times) -->
            <coupling-scheme:multi>

         <!-- TAG max-time
                  (can occur 0..1 times)
                            ATTR value:  -->
                  <max-time            value="{float}"/>

         <!-- TAG max-timesteps
                  (can occur 0..1 times)
                            ATTR value:  -->
                  <max-timesteps            value="{integer}"/>

         <!-- TAG timestep-length
                  (can occur 1 times)
                            ATTR value: 
                            ATTR valid-digits: 
                            ATTR method:  -->
                  <timestep-length            value="{float}(default:'-1')"            valid-digits="{integer}(default:'10')"            method="{string:'fixed' or 'first-participant'}(default:'fixed')"/>

         <!-- TAG participant
                  (can occur 1..* times)
                            ATTR name: 
                            ATTR control:  -->
                  <participant            name="{string}"            control="{boolean}(default:'0')"/>

         <!-- TAG exchange
                  (can occur 1..* times)
                            ATTR data: 
                            ATTR from: 
                            ATTR mesh: 
                            ATTR to: 
                            ATTR initialize:  -->
                  <exchange            data="{string}"            from="{string}"            mesh="{string}"            to="{string}"            initialize="{boolean}(default:'0')"/>

         <!-- TAG post-processing:constant
                  (can occur 0..1 times) -->
                  <post-processing:constant>

            <!-- TAG relaxation
                     (can occur 1 times)
                                  ATTR value:  -->
                        <relaxation               value="{float}"/>

         </post-processing:constant>

         <!-- TAG post-processing:aitken
                  (can occur 0..1 times) -->
                  <post-processing:aitken>

            <!-- TAG initial-relaxation
                     (can occur 1 times)
                                  ATTR value: 
                                  ATTR enforce:  -->
                        <initial-relaxation               value="{float}"               enforce="{boolean}(default:'0')"/>

            <!-- TAG data
                     (can occur 1..* times)
                                  ATTR mesh: 
                                  ATTR name:  -->
                        <data               mesh="{string}"               name="{string}"/>

         </post-processing:aitken>

         <!-- TAG post-processing:hierarchical-aitken
                  (can occur 0..1 times) -->
                  <post-processing:hierarchical-aitken>

            <!-- TAG initial-relaxation
                     (can occur 1 times)
                                  ATTR value: 
                                  ATTR enforce:  -->
                        <initial-relaxation               value="{float}"               enforce="{boolean}(default:'0')"/>

            <!-- TAG data
                     (can occur 1..* times)
                                  ATTR mesh: 
                                  ATTR name:  -->
                        <data               mesh="{string}"               name="{string}"/>

         </post-processing:hierarchical-aitken>

         <!-- TAG post-processing:IQN-ILS
                  (can occur 0..1 times) -->
                  <post-processing:IQN-ILS>

            <!-- TAG initial-relaxation
                     (can occur 1 times)
                                  ATTR value: 
                                  ATTR enforce:  -->
                        <initial-relaxation               value="{float}"               enforce="{boolean}(default:'0')"/>

            <!-- TAG max-used-iterations
                     (can occur 1 times)
                                  ATTR value:  -->
                        <max-used-iterations               value="{integer}"/>

            <!-- TAG timesteps-reused
                     (can occur 1 times)
                                  ATTR value:  -->
                        <timesteps-reused               value="{integer}"/>

            <!-- TAG data
                     (can occur 1..* times)
                                  ATTR scaling: To improve the performance of a parallel or a multi coupling schemes, data values can be manually scaled. We recommend, however, to use an automatic scaling via a preconditioner.
                                  ATTR mesh: 
                                  ATTR name:  -->
                        <data               scaling="{float}(default:'1')"               mesh="{string}"               name="{string}"/>

            <!-- TAG filter
                                          Type of filtering technique that is used to maintain good conditioning in the least-squares system. Possible filters:   QR1-filter: updateQR-dec with (relative) test R(i,i) < eps *||R||   QR1_absolute-filter: updateQR-dec with (absolute) test R(i,i) < eps|   QR2-filter: en-block QR-dec with test |v_orth| < eps * |v| Please note that a QR1 is based on Given's rotations whereas QR2 uses modified Gram-Schmidt. This can give different results even when no columns are filtered out.
                     (can occur 0..1 times)
                                  ATTR limit: 
                                  ATTR type:  -->
                        <filter               limit="{float}(default:'1e-16')"               type="{string:'QR1' or 'QR1-absolute' or 'QR2'}"/>

            <!-- TAG preconditioner
                     (can occur 0..1 times)
                                  ATTR freeze-after: After the given number of time steps, the preconditioner weights are freezed and the preconditioner acts like a constant preconditioner.
                                  ATTR type: To improve the performance of a parallel or a multi coupling schemes a preconditioner can be applied. A constant preconditioner scales every post-processing data by a constant value, which you can define as an attribute of data.  A value preconditioner scales every post-processing data by the norm of the data in the previous timestep. A residual preconditioner scales every post-processing data by the current residual. A residual-sum preconditioner scales every post-processing data by the sum of the residuals from the current timestep. -->
                        <preconditioner               freeze-after="{integer}(default:'-1')"               type="{string:'constant' or 'value' or 'residual' or 'residual-sum'}"/>

         </post-processing:IQN-ILS>

         <!-- TAG post-processing:IQN-IMVJ
                  (can occur 0..1 times)
                            ATTR always-build-jacobian: If set to true, the IMVJ will set up the Jacobian matrix in each coupling iteration, which is inefficient. If set to false (or not set) the Jacobian is only build in the last iteration and the updates are computed using (relatively) cheap MATVEC products. -->
                  <post-processing:IQN-IMVJ            always-build-jacobian="{boolean}(default:'0')">

            <!-- TAG initial-relaxation
                     (can occur 1 times)
                                  ATTR value: 
                                  ATTR enforce:  -->
                        <initial-relaxation               value="{float}"               enforce="{boolean}(default:'0')"/>

            <!-- TAG imvj-restart-mode
                                          Type of IMVJ restart mode that is used   no-restart: IMVJ runs in normal mode with explicit representation of Jacobian   RS-ZERO:    IMVJ runs in restart mode. After M time steps all Jacobain information is dropped, restart with no information   RS-LS:      IMVJ runs in restart mode. After M time steps a IQN-LS like approximation for the initial guess of the Jacobian is computed.   RS-SVD:     IMVJ runs in restart mode. After M time steps a truncated SVD of the Jacobian is updated.   RS-SLIDE:   IMVJ runs in sliding window restart mode. 
                     (can occur 0..1 times)
                                  ATTR truncation-threshold: If IMVJ restart-mode=RS-SVD, the truncation threshold for the updated SVD can be set.
                                  ATTR chunk-size: Specifies the number of time steps M after which the IMVJ restarts, if run in restart-mode. Defaul value is M=8.
                                  ATTR reused-timesteps-at-restart: If IMVJ restart-mode=RS-LS, the number of reused time steps at restart can be specified.
                                  ATTR type:  -->
                        <imvj-restart-mode               truncation-threshold="{float}(default:'0.0001')"               chunk-size="{integer}(default:'8')"               reused-timesteps-at-restart="{integer}(default:'8')"               type="{string:'no-restart' or 'RS-0' or 'RS-LS' or 'RS-SVD' or 'RS-SLIDE'}(default:'RS-SVD')"/>

            <!-- TAG max-used-iterations
                     (can occur 1 times)
                                  ATTR value:  -->
                        <max-used-iterations               value="{integer}"/>

            <!-- TAG timesteps-reused
                     (can occur 1 times)
                                  ATTR value:  -->
                        <timesteps-reused               value="{integer}"/>

            <!-- TAG data
                     (can occur 1..* times)
                                  ATTR scaling: To improve the performance of a parallel or a multi coupling schemes, data values can be manually scaled. We recommend, however, to use an automatic scaling via a preconditioner.
                                  ATTR mesh: 
                                  ATTR name:  -->
                        <data               scaling="{float}(default:'1')"               mesh="{string}"               name="{string}"/>

            <!-- TAG filter
                                          Type of filtering technique that is used to maintain good conditioning in the least-squares system. Possible filters:   QR1-filter: updateQR-dec with (relative) test R(i,i) < eps *||R||   QR1_absolute-filter: updateQR-dec with (absolute) test R(i,i) < eps|   QR2-filter: en-block QR-dec with test |v_orth| < eps * |v| Please note that a QR1 is based on Given's rotations whereas QR2 uses modified Gram-Schmidt. This can give different results even when no columns are filtered out.
                     (can occur 0..1 times)
                                  ATTR limit: 
                                  ATTR type:  -->
                        <filter               limit="{float}(default:'1e-16')"               type="{string:'QR1' or 'QR1-absolute' or 'QR2'}"/>

            <!-- TAG preconditioner
                     (can occur 0..1 times)
                                  ATTR freeze-after: After the given number of time steps, the preconditioner weights are freezed and the preconditioner acts like a constant preconditioner.
                                  ATTR type: To improve the performance of a parallel or a multi coupling schemes a preconditioner can be applied. A constant preconditioner scales every post-processing data by a constant value, which you can define as an attribute of data.  A value preconditioner scales every post-processing data by the norm of the data in the previous timestep. A residual preconditioner scales every post-processing data by the current residual. A residual-sum preconditioner scales every post-processing data by the sum of the residuals from the current timestep. -->
                        <preconditioner               freeze-after="{integer}(default:'-1')"               type="{string:'constant' or 'value' or 'residual' or 'residual-sum'}"/>

         </post-processing:IQN-IMVJ>

         <!-- TAG post-processing:MM
                  (can occur 0..1 times) -->
                  <post-processing:MM>

            <!-- TAG post-processing:constant
                     (can occur 0..1 times) -->
                        <post-processing:constant>

               <!-- TAG relaxation
                        (can occur 1 times)
                                        ATTR value:  -->
                              <relaxation                  value="{float}"/>

            </post-processing:constant>

            <!-- TAG post-processing:aitken
                     (can occur 0..1 times) -->
                        <post-processing:aitken>

               <!-- TAG initial-relaxation
                        (can occur 1 times)
                                        ATTR value: 
                                        ATTR enforce:  -->
                              <initial-relaxation                  value="{float}"                  enforce="{boolean}(default:'0')"/>

               <!-- TAG data
                        (can occur 1..* times)
                                        ATTR mesh: 
                                        ATTR name:  -->
                              <data                  mesh="{string}"                  name="{string}"/>

            </post-processing:aitken>

            <!-- TAG post-processing:hierarchical-aitken
                     (can occur 0..1 times) -->
                        <post-processing:hierarchical-aitken>

               <!-- TAG initial-relaxation
                        (can occur 1 times)
                                        ATTR value: 
                                        ATTR enforce:  -->
                              <initial-relaxation                  value="{float}"                  enforce="{boolean}(default:'0')"/>

               <!-- TAG data
                        (can occur 1..* times)
                                        ATTR mesh: 
                                        ATTR name:  -->
                              <data                  mesh="{string}"                  name="{string}"/>

            </post-processing:hierarchical-aitken>

            <!-- TAG post-processing:IQN-ILS
                     (can occur 0..1 times) -->
                        <post-processing:IQN-ILS>

               <!-- TAG initial-relaxation
                        (can occur 1 times)
                                        ATTR value: 
                                        ATTR enforce:  -->
                              <initial-relaxation                  value="{float}"                  enforce="{boolean}(default:'0')"/>

               <!-- TAG max-used-iterations
                        (can occur 1 times)
                                        ATTR value:  -->
                              <max-used-iterations                  value="{integer}"/>

               <!-- TAG timesteps-reused
                        (can occur 1 times)
                                        ATTR value:  -->
                              <timesteps-reused                  value="{integer}"/>

               <!-- TAG data
                        (can occur 1..* times)
                                        ATTR scaling: To improve the performance of a parallel or a multi coupling schemes, data values can be manually scaled. We recommend, however, to use an automatic scaling via a preconditioner.
                                        ATTR mesh: 
                                        ATTR name:  -->
                              <data                  scaling="{float}(default:'1')"                  mesh="{string}"                  name="{string}"/>

               <!-- TAG filter
                                                Type of filtering technique that is used to maintain good conditioning in the least-squares system. Possible filters:   QR1-filter: updateQR-dec with (relative) test R(i,i) < eps *||R||   QR1_absolute-filter: updateQR-dec with (absolute) test R(i,i) < eps|   QR2-filter: en-block QR-dec with test |v_orth| < eps * |v| Please note that a QR1 is based on Given's rotations whereas QR2 uses modified Gram-Schmidt. This can give different results even when no columns are filtered out.
                        (can occur 0..1 times)
                                        ATTR limit: 
                                        ATTR type:  -->
                              <filter                  limit="{float}(default:'1e-16')"                  type="{string:'QR1' or 'QR1-absolute' or 'QR2'}"/>

               <!-- TAG preconditioner
                        (can occur 0..1 times)
                                        ATTR freeze-after: After the given number of time steps, the preconditioner weights are freezed and the preconditioner acts like a constant preconditioner.
                                        ATTR type: To improve the performance of a parallel or a multi coupling schemes a preconditioner can be applied. A constant preconditioner scales every post-processing data by a constant value, which you can define as an attribute of data.  A value preconditioner scales every post-processing data by the norm of the data in the previous timestep. A residual preconditioner scales every post-processing data by the current residual. A residual-sum preconditioner scales every post-processing data by the sum of the residuals from the current timestep. -->
                              <preconditioner                  freeze-after="{integer}(default:'-1')"                  type="{string:'constant' or 'value' or 'residual' or 'residual-sum'}"/>

            </post-processing:IQN-ILS>

            <!-- TAG post-processing:IQN-IMVJ
                     (can occur 0..1 times)
                                  ATTR always-build-jacobian: If set to true, the IMVJ will set up the Jacobian matrix in each coupling iteration, which is inefficient. If set to false (or not set) the Jacobian is only build in the last iteration and the updates are computed using (relatively) cheap MATVEC products. -->
                        <post-processing:IQN-IMVJ               always-build-jacobian="{boolean}(default:'0')">

               <!-- TAG initial-relaxation
                        (can occur 1 times)
                                        ATTR value: 
                                        ATTR enforce:  -->
                              <initial-relaxation                  value="{float}"                  enforce="{boolean}(default:'0')"/>

               <!-- TAG imvj-restart-mode
                                                Type of IMVJ restart mode that is used   no-restart: IMVJ runs in normal mode with explicit representation of Jacobian   RS-ZERO:    IMVJ runs in restart mode. After M time steps all Jacobain information is dropped, restart with no information   RS-LS:      IMVJ runs in restart mode. After M time steps a IQN-LS like approximation for the initial guess of the Jacobian is computed.   RS-SVD:     IMVJ runs in restart mode. After M time steps a truncated SVD of the Jacobian is updated.   RS-SLIDE:   IMVJ runs in sliding window restart mode. 
                        (can occur 0..1 times)
                                        ATTR truncation-threshold: If IMVJ restart-mode=RS-SVD, the truncation threshold for the updated SVD can be set.
                                        ATTR chunk-size: Specifies the number of time steps M after which the IMVJ restarts, if run in restart-mode. Defaul value is M=8.
                                        ATTR reused-timesteps-at-restart: If IMVJ restart-mode=RS-LS, the number of reused time steps at restart can be specified.
                                        ATTR type:  -->
                              <imvj-restart-mode                  truncation-threshold="{float}(default:'0.0001')"                  chunk-size="{integer}(default:'8')"                  reused-timesteps-at-restart="{integer}(default:'8')"                  type="{string:'no-restart' or 'RS-0' or 'RS-LS' or 'RS-SVD' or 'RS-SLIDE'}(default:'RS-SVD')"/>

               <!-- TAG max-used-iterations
                        (can occur 1 times)
                                        ATTR value:  -->
                              <max-used-iterations                  value="{integer}"/>

               <!-- TAG timesteps-reused
                        (can occur 1 times)
                                        ATTR value:  -->
                              <timesteps-reused                  value="{integer}"/>

               <!-- TAG data
                        (can occur 1..* times)
                                        ATTR scaling: To improve the performance of a parallel or a multi coupling schemes, data values can be manually scaled. We recommend, however, to use an automatic scaling via a preconditioner.
                                        ATTR mesh: 
                                        ATTR name:  -->
                              <data                  scaling="{float}(default:'1')"                  mesh="{string}"                  name="{string}"/>

               <!-- TAG filter
                                                Type of filtering technique that is used to maintain good conditioning in the least-squares system. Possible filters:   QR1-filter: updateQR-dec with (relative) test R(i,i) < eps *||R||   QR1_absolute-filter: updateQR-dec with (absolute) test R(i,i) < eps|   QR2-filter: en-block QR-dec with test |v_orth| < eps * |v| Please note that a QR1 is based on Given's rotations whereas QR2 uses modified Gram-Schmidt. This can give different results even when no columns are filtered out.
                        (can occur 0..1 times)
                                        ATTR limit: 
                                        ATTR type:  -->
                              <filter                  limit="{float}(default:'1e-16')"                  type="{string:'QR1' or 'QR1-absolute' or 'QR2'}"/>

               <!-- TAG preconditioner
                        (can occur 0..1 times)
                                        ATTR freeze-after: After the given number of time steps, the preconditioner weights are freezed and the preconditioner acts like a constant preconditioner.
                                        ATTR type: To improve the performance of a parallel or a multi coupling schemes a preconditioner can be applied. A constant preconditioner scales every post-processing data by a constant value, which you can define as an attribute of data.  A value preconditioner scales every post-processing data by the norm of the data in the previous timestep. A residual preconditioner scales every post-processing data by the current residual. A residual-sum preconditioner scales every post-processing data by the sum of the residuals from the current timestep. -->
                              <preconditioner                  freeze-after="{integer}(default:'-1')"                  type="{string:'constant' or 'value' or 'residual' or 'residual-sum'}"/>

            </post-processing:IQN-IMVJ>

            <!-- TAG post-processing:broyden
                     (can occur 0..1 times) -->
                        <post-processing:broyden>

               <!-- TAG initial-relaxation
                        (can occur 1 times)
                                        ATTR value: 
                                        ATTR enforce:  -->
                              <initial-relaxation                  value="{float}"                  enforce="{boolean}(default:'0')"/>

               <!-- TAG max-used-iterations
                        (can occur 1 times)
                                        ATTR value:  -->
                              <max-used-iterations                  value="{integer}"/>

               <!-- TAG timesteps-reused
                        (can occur 1 times)
                                        ATTR value:  -->
                              <timesteps-reused                  value="{integer}"/>

               <!-- TAG data
                        (can occur 1..* times)
                                        ATTR scaling: To improve the performance of a parallel or a multi coupling schemes, data values can be manually scaled. We recommend, however, to use an automatic scaling via a preconditioner.
                                        ATTR mesh: 
                                        ATTR name:  -->
                              <data                  scaling="{float}(default:'1')"                  mesh="{string}"                  name="{string}"/>

            </post-processing:broyden>

            <!-- TAG estimate-jacobian
                     (can occur 0..1 times)
                                  ATTR value: If manifold mapping is used as post-processing one can switch between explicit estimation and updating of the Jacobian (multi-vector method) and a matrix free computation. The default is matrix free. -->
                        <estimate-jacobian               value="{boolean}"/>

            <!-- TAG max-used-iterations
                     (can occur 1 times)
                                  ATTR value:  -->
                        <max-used-iterations               value="{integer}"/>

            <!-- TAG timesteps-reused
                     (can occur 1 times)
                                  ATTR value:  -->
                        <timesteps-reused               value="{integer}"/>

            <!-- TAG data
                     (can occur 1..* times)
                                  ATTR scaling: To improve the performance of a parallel or a multi coupling schemes, data values can be manually scaled. We recommend, however, to use an automatic scaling via a preconditioner.
                                  ATTR mesh: 
                                  ATTR name:  -->
                        <data               scaling="{float}(default:'1')"               mesh="{string}"               name="{string}"/>

            <!-- TAG filter
                                          Type of filtering technique that is used to maintain good conditioning in the least-squares system. Possible filters:   QR1-filter: updateQR-dec with (relative) test R(i,i) < eps *||R||   QR1_absolute-filter: updateQR-dec with (absolute) test R(i,i) < eps|   QR2-filter: en-block QR-dec with test |v_orth| < eps * |v| Please note that a QR1 is based on Given's rotations whereas QR2 uses modified Gram-Schmidt. This can give different results even when no columns are filtered out.
                     (can occur 0..1 times)
                                  ATTR limit: 
                                  ATTR type:  -->
                        <filter               limit="{float}(default:'1e-16')"               type="{string:'QR1' or 'QR1-absolute' or 'QR2'}"/>

            <!-- TAG preconditioner
                     (can occur 0..1 times)
                                  ATTR freeze-after: After the given number of time steps, the preconditioner weights are freezed and the preconditioner acts like a constant preconditioner.
                                  ATTR type: To improve the performance of a parallel or a multi coupling schemes a preconditioner can be applied. A constant preconditioner scales every post-processing data by a constant value, which you can define as an attribute of data.  A value preconditioner scales every post-processing data by the norm of the data in the previous timestep. A residual preconditioner scales every post-processing data by the current residual. A residual-sum preconditioner scales every post-processing data by the sum of the residuals from the current timestep. -->
                        <preconditioner               freeze-after="{integer}(default:'-1')"               type="{string:'constant' or 'value' or 'residual' or 'residual-sum'}"/>

         </post-processing:MM>

         <!-- TAG post-processing:broyden
                  (can occur 0..1 times) -->
                  <post-processing:broyden>

            <!-- TAG initial-relaxation
                     (can occur 1 times)
                                  ATTR value: 
                                  ATTR enforce:  -->
                        <initial-relaxation               value="{float}"               enforce="{boolean}(default:'0')"/>

            <!-- TAG max-used-iterations
                     (can occur 1 times)
                                  ATTR value:  -->
                        <max-used-iterations               value="{integer}"/>

            <!-- TAG timesteps-reused
                     (can occur 1 times)
                                  ATTR value:  -->
                        <timesteps-reused               value="{integer}"/>

            <!-- TAG data
                     (can occur 1..* times)
                                  ATTR scaling: To improve the performance of a parallel or a multi coupling schemes, data values can be manually scaled. We recommend, however, to use an automatic scaling via a preconditioner.
                                  ATTR mesh: 
                                  ATTR name:  -->
                        <data               scaling="{float}(default:'1')"               mesh="{string}"               name="{string}"/>

         </post-processing:broyden>

         <!-- TAG absolute-convergence-measure
                  (can occur 0..* times)
                            ATTR limit: 
                            ATTR level: For multi-level based coupling schemes: Indicates the coarseness level of the associated coupling data for this convergence measure.
                            ATTR data: Data to be measured.
                            ATTR mesh: Mesh holding the data.
                            ATTR suffices: If true, suffices to lead to convergence. -->
                  <absolute-convergence-measure            limit="{float}"            level="{integer}(default:'0')"            data="{string}"            mesh="{string}"            suffices="{boolean}(default:'0')"/>

         <!-- TAG relative-convergence-measure
                  (can occur 0..* times)
                            ATTR limit: 
                            ATTR level: For multi-level based coupling schemes: Indicates the coarseness level of the associated coupling data for this convergence measure.
                            ATTR data: Data to be measured.
                            ATTR mesh: Mesh holding the data.
                            ATTR suffices: If true, suffices to lead to convergence. -->
                  <relative-convergence-measure            limit="{float}"            level="{integer}(default:'0')"            data="{string}"            mesh="{string}"            suffices="{boolean}(default:'0')"/>

         <!-- TAG residual-relative-convergence-measure
                  (can occur 0..* times)
                            ATTR limit: 
                            ATTR level: For multi-level based coupling schemes: Indicates the coarseness level of the associated coupling data for this convergence measure.
                            ATTR data: Data to be measured.
                            ATTR mesh: Mesh holding the data.
                            ATTR suffices: If true, suffices to lead to convergence. -->
                  <residual-relative-convergence-measure            limit="{float}"            level="{integer}(default:'0')"            data="{string}"            mesh="{string}"            suffices="{boolean}(default:'0')"/>

         <!-- TAG min-iteration-convergence-measure
                  (can occur 0..* times)
                            ATTR level: For multi-level based coupling schemes: Indicates the coarseness level of the associated coupling data for this convergence measure.
                            ATTR min-iterations: 
                            ATTR data: Data to be measured.
                            ATTR mesh: Mesh holding the data.
                            ATTR suffices: If true, suffices to lead to convergence. -->
                  <min-iteration-convergence-measure            level="{integer}(default:'0')"            min-iterations="{integer}"            data="{string}"            mesh="{string}"            suffices="{boolean}(default:'0')"/>

         <!-- TAG max-iterations
                  (can occur 0..1 times)
                            ATTR value:  -->
                  <max-iterations            value="{integer}"/>

         <!-- TAG extrapolation-order
                                    Sets order of predictor of interface values for first participant.
                  (can occur 0..1 times)
                            ATTR value:  -->
                  <extrapolation-order            value="{integer}"/>

      </coupling-scheme:multi>

   </solver-interface>

</precice-configuration>
```