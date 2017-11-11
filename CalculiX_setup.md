# Setup of FEM simulation with CalculiX
After installing and configuring CalculiX, we can use it to run the coupled simulation. 
Similar to SU2, CalculiX requires mesh and configuration files. These files should be placed in the working directory. In the following, we briefly describe the files used for our example.
The general layout of configuration files is described in the tutorial for the [preCICE adapter for CaculiX](https://github.com/precice/calculix-adapter).

Mesh is provided through files `all.msh`, `fix1_beam.nam`, and `interface_beam.nam`. The actual mesh with node coordinates and definition of elements is given in `all.msh`. We use 68 nodes to define five brick elements with high-order shape functions ([C3D20 elements](http://web.mit.edu/calculix_v2.7/CalculiX/ccx_2.7/doc/ccx/node29.html)):

`fix1_beam.nam` contains indices of boundary nodes where displacement is set to zero (bottom surface).
Finally, `interface.nam` defines the set of nodes that lie on the wet surface -- i.e. the part exposed to the fluid flow. Data between both solvers is exchanged at these nodes during the coupled simulation.

The first configuration file, `config.yml`, provides input to preCICE adapter for CalculiX:
```
participants:
    Calculix:
        interfaces:
        - nodes-mesh: Calculix_Mesh
          patch: surface
          read-data: [Forces0]
          write-data: [DisplacementDeltas0]

precice-config-file: ./precice-config.xml
```
For our example we specify only one participating instance of CalculiX, as there is a single solid object. 
In the following lines we define an exchange interface. First we specify the interface name "Calcilix_Mesh" and provide the interface nodes via the set "surface" defined in `interface.nam`. 
In our example of fluid-structure interaction, CalculiX gets forces as input -- `read-data` -- and outputs the resulting displacements -- `write-data`.
Note that the names of `participants`, `nodes-mesh`, `read-data` and `write-data` must match the names given in the `precice-config.xml` file, the path to which is provided in the last line. 
Contents of this preCICE configuration file are described in the [next section](https://github.com/sltmyr/precice/wiki/preCICE-Setup).

The second file, `flap.inp`, is used to configure the CalculiX solver:
```
*INCLUDE, INPUT=all.msh
*INCLUDE, INPUT=fix1.nam
*INCLUDE, INPUT=fix2.nam
*INCLUDE, INPUT=fix3.nam
*INCLUDE, INPUT=interface.nam
*MATERIAL, Name=EL
*ELASTIC
 100000000, 0.3
*DENSITY
 10000.0
*SOLID SECTION, Elset=Eall, Material=EL
*STEP, NLGEOM, INC=1000000
*DYNAMIC
0.01, 5.0
*BOUNDARY
 Nfix1, 3, 3, 0
 Nfix2, 1, 1, 0
 Nfix2, 3, 3, 0
 Nfix3, 1, 3, 0
*CLOAD
 Ninterface, 1, 0.0
 Ninterface, 2, 0.0
 Ninterface, 3, 0.0
*NODE FILE
 U
*EL FILE
 S, E
*END STEP
``` 
The content of this file barely differs from configuration files that are used in CalculiX for FEM simulations without coupling and is explained on the [developers' website](http://www.dhondt.de). Note that, as mentioned in the description of the [preCICE adapter for CaculiX](https://github.com/precice/calculix-adapter), we can only couple the non-linear CalculiX solver (keyword "NLGEOM") and have to provide artificial load of zero magnitude at the interface nodes ("CLOAD") to initialize the data structure used by CalculiX.

With the described files in the working directory, the adapted version of CalculiX can be used in the coupled setup.