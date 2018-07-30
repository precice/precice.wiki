preCICE needs to be configured at runtime via an `xml` file, typically named `precice-config.xml`. Here, you specify which solvers participate in the coupled simulation, which coupling data values they exchange, which numerical methods are used for data mapping and fixed-point acceleration and many other things. 

On this page, we give a brief introduction to the configuration file. We want to start with an example, the [1D FSI Example](1D-Example) explains its configuration file in [detail](Configuration-File-Serial). Besides this page, there is look-up reference for all valid configuration options. We recommend to only use the reference if you want to look-up a certain option, not as a configuration manual. You can auto-generate the reference like this:
```
./binprecice xml > manual.xml
``` 
Note that in the `develop` branch (and the future preCICE releases) you need to explicitly specify that you want to build the `binprecice` target.

A recent copy of the reference can be found [here](XML-Reference).

***
The configuration consists, in general, of five parts.
```xml
     <precice-configuration>
        <solver-interface>
           <data .../>
           <mesh .../>
           <participant .../>
           <m2n .../>
           <coupling-scheme .../>
        </solverInterface>
     </precice-configuration>
```

## 1. Coupling data

You need to define which data values the coupled solvers want exchange, e.g. displacements, forces, velocities, or temperature. 
```xml
<data:scalar name="Temperature"/>
<data:vector name="Forces"/>
```
Once you have defined these fields, you can use the preCICE API to access them: 
```c++
int temperatureID = precice.getDataID("Temperature", meshID);
``` 

***

## 2. Coupling meshes

Next, you can define the interface coupling meshes.
```xml
<mesh name="MyMesh"> 
    <use-data name="Temperature"/> 
    <use-data name="Forces"/> 
</mesh> 
```
With the preCICE API, you get an ID for each mesh:
```c++
int meshID = precice.getMeshID("MyMesh");
```

***

## 3. Coupling participants

Each solver that participates in the coupled simulation needs a participant definition. It is obvious that you need to define at least two participants.
```xml
<participant name="MySolver1"> 
    <use-mesh name="MyMesh" provide="yes"/> 
    <write-data name="Temperature" mesh="MyMesh"/> 
    <read-data name="Forces" mesh="MyMesh"/> 
...
</participant>
```
If name of the participant has to coincide with the name you give when creating the preCICE interface object:
```c++
precice::SolverInterface precice("MySolver1",rank,size);
```
The participant _provides_ the mesh. This means, you have to define the coordinates:
```c++
precice.setMeshVertices(meshID, vertexSize, coords, vertexIDs);
```
The other option is to receive the mesh coordinates from another participant (who defines them):
```xml
    <use-mesh name="MyMesh2" from="MySolver2"/> 
```
If a participant uses at least two meshes, you can define a data mapping between both:
```xml
    <mapping:nearest-neighbor direction="write" from="MyMesh1" to="MyMesh2" constraint="consistent"/> 
```
_nearest-neighbor_ means that the nearest-neighbor mapping method is used to map the points of _MyMesh1_ to _MyMesh2_. There are also options for a nearest-projection or for a Radial Basis Function mapping. Please refer to the [XML reference](https://github.com/precice/precice/wiki/Configuration/XML-Reference) and to [our reference paper](http://www.sciencedirect.com/science/article/pii/S0045793016300974) for more details.

_constraint_ accepts the values _consistent_ or _conservative_. Read more on this in the [Changes for Parallel Solvers](https://github.com/precice/precice/wiki/Changes-for-Parallel-Solvers).

***

## 4. Communication

If two participants should exchange data, they need a communication channel.
```xml
<m2n:sockets from="MySolver1" to="MySolver2" />   
```
Which solver is _from_ and which is _to_ makes only a minor performance difference at initialization. Normally nothing to worry about. 

***

## 5. Coupling scheme

At last, you need to define how the two participants exchange data. If want an explicit coupling scheme (no coupling subiteration), you can use:

```xml
<coupling-scheme:parallel-explicit> 
    <participants first="MySolver1" second="MySolver2"/> 
    <max-time value="1.0"/> 
    <timestep-length value="1e-2"/> 
</coupling-scheme:parallel-explicit>    
```

_parallel_ means here that both solver run at the same time. In this case, who is _first_ and _second_ only plays a minor role. _max-time_ is the complete simulation time. Afterwards 
```c++
precice.isCouplingOngoing()
```
will return `false`. The _timestep-length_, is the coupling timestep length. This means if a solver uses a smaller timestep size, he subcycles, i.e. needs more smaller timesteps untill data is exchanged.

For implicit coupling, i.e. both solver subiterate in every timestep until convergence, the configuration looks a bit more complicated. Please simply refer to the given examples, e.g. the [1D Tutorial](Configuration-File-Serial).

