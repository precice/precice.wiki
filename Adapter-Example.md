## Step by step tutorial for building adapters
Do you want to build your own adapter? It is not so difficult if you *approach it step-by-step*! In this tutorial, we  build an example adapter going through all steps. Once you are through, you should also have a look at the [definite API documentation](https://www.precice.org/doxygen/master/classprecice_1_1SolverInterface.html). Note that this example refers to preCICE v2.x: [see the differences from preCICE v1.x](https://github.com/precice/precice/wiki/Porting-adapters-from-preCICE-1.x-to-2.x).

[Contact us](https://www.precice.org/resources/#contact) if you have any questions. Even if you don't have any questions, please [let us know about your experience when your adapter is ready](https://precice.typeform.com/to/IeiyKF)!

## Table of contents
* Step 1: [Preparing your fluid solver](#preparing-your-fluid-solver)
* Step 2: [Steering methods](#steering-methods)
* Step 3: [Mesh and data access](#mesh-and-data-access)
* Step 4: [Implicit coupling](#implicit-coupling)
* Step 5: [Initializing coupling data](#initializing-coupling-data)
* Step 6: [Defining mesh connectivity](#defining-mesh-connectivity)
* Step 7: [Building an adapter in software development point of view](#building-an-adapter-in-software-development-point-of-view)

## Preparing your fluid solver

We prepare a fluid solver for fluid-structure interaction. Note that `solver` here refers to the complete simulation code (not the linear algebra solver). With `participant`, we refer to a solver in a coupled simulation.

We assume that your fluid solver looks like this:
```cpp
turnOnSolver(); //e.g. setup and partition mesh 

double dt; // solver timestep size

while (not simulationDone()){ // time loop
	dt = beginTimeStep(); // e.g. compute adaptive dt 
	computeTimeStep(dt);
	endTimeStep(); // e.g. update variables, increment time
}
turnOffSolver();
```

The example is borrowed from the [thesis of Benjamin](https://mediatum.ub.tum.de/doc/1320661/document.pdf) (Section 2. An Introduction to preCICE), where you can find more detailed information. Some part of the preCICE API is briefly described in each step, but for more detailed descriptions please refer to the actual [source code documentation](https://www.precice.org/doxygen/master/classprecice_1_1SolverInterface.html). In this tutorial, we use the `C++` API of preCICE. The API is, however, also available in other scientific programming languages: plain `C`, `Fortran 90/95`, `Fortran 2003`, and `Python`, (see [non-C++ APIs](https://github.com/precice/precice/wiki/Non%E2%80%93standard-APIs)). All the API methods reside in the namespace `precice`. 

As a first preparation step, you need to include the preCICE library headers. In C++, you need to include the file [SolverInterface.hpp](https://github.com/precice/precice/blob/develop/src/precice/SolverInterface.hpp). Again, see also the [instructions for other programming languages](https://github.com/precice/precice/wiki/Non%E2%80%93standard-APIs).

## Steering methods
The API is located in `precice::SolverInterface`, and its constructor requires the participant's name, the preCICE configuration file's name and the `rank` and `size` of the current thread. Once the basic preCICE interface is set up, we can *steer* the behaviour of preCICE. The following calls to the API are introduced:

```cpp
SolverInterface( String participantName, String configurationFileName, int rank, int size );
double initialize();
double advance ( double computedTimestepLength ); 
void finalize();
```

`initialize` establishes communication channels, sets up data structures of preCICE, and returns the maximum timestep length the solver should compute next.

`advance` needs to be called after the computation of every timestep. As an argument, you have to pass the solver's computed timestep length to preCICE. It returns the next maximum timestep size you can use ([more details on timestep sizes](Adapter's-Time-Step-Sizes)). More importantly, it applies mapping schemes, communicates coupling data, and solves the fixed-point equation.

`finalize` frees the preCICE data structures and closes communication channels.

The following code shows your fluid solver extended with the preCICE steering methods.

```cpp
turnOnSolver(); //e.g. setup and partition mesh 

precice::SolverInterface precice("FluidSolver","precice-config.xml",rank,size); // constructor

double dt; // solver timestep size
double precice_dt; // maximum precice timestep size

precice_dt = precice.initialize();
while (not simulationDone()){ // time loop
	dt = beginTimeStep(); // e.g. compute adaptive dt 
	dt = min(precice_dt, dt);
	computeTimeStep(dt);
	precice_dt = precice.advance(dt);
	endTimeStep(); // e.g. update variables, increment time
}
precice.finalize(); // frees data structures and closes communication channels
turnOffSolver();
```


## Mesh and data access
Next, you should tell preCICE about your coupling mesh. Coupling meshes and associated data fields are defined in the configuration xml file and the concrete values are accessed though the API:

```cpp
int getMeshID (const std::string& meshName);
int setMeshVertex (int meshID, const double* position);
void setMeshVertices (int meshID, int size, double* positions, int* ids);
```

`getMeshID` returns the ID of the participant's mesh.

`setMeshVertex` defines the vertex coordinates of a single mesh vertex and returns a vertex ID, which can be used to refer to this vertex.

`setMeshVertices` defines multiple vertices at once for performance reasons.

For coupling data access, the following list of calls to the API are introduced:

```cpp
int getDataID (const std::string& dataName, int meshID);
void writeVectorData (int dataID, int vertexID, const double* value);
void writeBlockVectorData (int dataID, int size, int* vertexIDs, double* values);
```

`getDataID` returns the data ID (e.g. for "Displacements", "Forces", etc).

`writeVectorData` writes vector data to the preCICE data structure.

`writeBlockVectorData` writes multiple vector data at once for performance reasons. 

Similarly, there are methods for reading coupling data: `readVectorData` and `readBlockVectorData`. Furthermore,
preCICE distinguishes between scalar and vector data. For scalar data, similar methods exist (please refer to the [source code](https://github.com/precice/precice/blob/develop/src/precice/SolverInterface.hpp)).

Note that the `vertexID`/`vertexIDs` get values defined by preCICE and should not be assumed to be ordered or in any other way predictable. In order to read and write data, always use the `vertexID`/`vertexIDs` that you got from `setMeshVertex`/`setMeshVertices`.

The following code shows how the mesh & data access API is incorporated.

```cpp
turnOnSolver(); //e.g. setup and partition mesh 

precice::SolverInterface precice("FluidSolver","precice-config.xml",rank,size); // constructor

int dim = precice.getDimensions();
int meshID = precice.getMeshID("FluidMesh");
int vertexSize; // number of vertices at wet surface 
// determine vertexSize
double* coords = new double[vertexSize*dim]; // coords of vertices at wet surface 
// determine coordinates
int* vertexIDs = new int[vertexSize];
precice.setMeshVertices(meshID, vertexSize, coords, vertexIDs); 
delete[] coords;

int displID = precice.getDataID("Displacements", meshID); 
int forceID = precice.getDataID("Forces", meshID); 
double* forces = new double[vertexSize*dim];
double* displacements = new double[vertexSize*dim];

double dt; // solver timestep size
double precice_dt; // maximum precice timestep size

precice_dt = precice.initialize();
while (not simulationDone()){ // time loop
        precice.readBlockVectorData(displID, vertexSize, vertexIDs, displacements);
	setDisplacements(displacements);
	dt = beginTimeStep(); // e.g. compute adaptive dt 
	dt = min(precice_dt, dt);
	computeTimeStep(dt);
	computeForces(forces);
	precice.writeBlockVectorData(forceID, vertexSize, vertexIDs, forces);
	precice_dt = precice.advance(dt);
	endTimeStep(); // e.g. update variables, increment time
}
precice.finalize(); // frees data structures and closes communication channels
delete[] vertexIDs, forces, displacements;
turnOffSolver();
```

Note that your solver needs to provide `computeForces` and `setDisplacements` (or similar methods).  

Once your adapter reaches this point you may test your adapter against one of our [dummies](https://github.com/precice/precice/tree/develop/examples/solverdummies).

Here, use the following `precice-config.xml`: 

```xml
<?xml version="1.0"?>

<precice-configuration>

  <solver-interface dimensions="3">

    <data:vector name="Forces" />
    <data:vector name="Displacements" />

    <mesh name="FluidMesh">
      <use-data name="Forces" />
      <use-data name="Displacements" />
    </mesh>

    <mesh name="StructureMesh">
      <use-data name="Forces" />
      <use-data name="Displacements" />
    </mesh>

    <participant name="FluidSolver">
      <use-mesh name="FluidMesh" provide="yes" />
      <use-mesh name="StructureMesh" from="StructureSolver" />
      <write-data name="Forces" mesh="FluidMesh" />
      <read-data  name="Displacements" mesh="FluidMesh" />
      <mapping:nearest-neighbor direction="write" from="FluidMesh" to="StructureMesh" constraint="conservative" />
      <mapping:nearest-neighbor direction="read" from="StructureMesh" to="FluidMesh" constraint="consistent"  />
    </participant>

    <participant name="StructureSolver">
      <use-mesh name="StructureMesh" provide="yes"/>
      <write-data name="Displacements" mesh="StructureMesh" />
      <read-data  name="Forces" mesh="StructureMesh" />
    </participant>

    <m2n:sockets from="FluidSolver" to="StructureSolver" />

    <coupling-scheme:serial-explicit>
      <participants first="FluidSolver" second="StructureSolver" />
      <max-time-windows value="10" />
      <time-window-size value="1.0" />
      <exchange data="Forces" mesh="StructureMesh" from="FluidSolver" to="StructureSolver" />
      <exchange data="Displacements" mesh="StructureMesh" from="StructureSolver" to="FluidSolver"/>
    </coupling-scheme:serial-explicit>

  </solver-interface>

</precice-configuration>
```

## Implicit coupling
So far, we've dealt with explicit coupling. Let's now move onto implicit coupling. To this end, preCICE offers various auxiliary methods for specific solver needs. For example, actions allow to trigger events, such as reading and writing iteration checkpoints, necessary for the implicit coupling. The following API calls are introduced:

```cpp
bool isActionRequired(const std::string& action)
void markActionFulfilled(const std::string& action)
const std::string& constants::actionReadIterationCheckpoint()
const std::string& constants::actionWriteIterationCheckpoint()
bool isCouplingOngoing()
```

`isActionRequired` inquires the necessity of a certain action. It takes a string argument to reference the action.

`markActionFulfilled` tells preCICE that the action is fulfilled. 

`isCouplingOngoing` lets preCICE steer the end of the coupled simulation

Methods in `precice::constants` namespace return a string to reference a specific action for implicit coupling.

The following code shows an example of an adapter with the aforementioned steps combined to enable implicit coupling.

```cpp
turnOnSolver(); //e.g. setup and partition mesh 

precice::SolverInterface precice("FluidSolver","precice-config.xml",rank,size); // constructor

const std::string& coric = precice::constants::actionReadIterationCheckpoint(); 
const std::string& cowic = precice::constants::actionWriteIterationCheckpoint();

int dim = precice.getDimension();
int meshID = precice.getMeshID("FluidMesh");
int vertexSize; // number of vertices at wet surface 
// determine vertexSize
double* coords = new double[vertexSize*dim]; // coords of vertices at wet surface 
// determine coordinates
int* vertexIDs = new int[vertexSize];
precice.setMeshVertices(meshID, vertexSize, coords, vertexIDs); 
delete[] coords;

int displID = precice.getDataID("Displacements", meshID); 
int forceID = precice.getDataID("Forces", meshID); 
double* forces = new double[vertexSize*dim];
double* displacements = new double[vertexSize*dim];

double dt; // solver timestep size
double precice_dt; // maximum precice timestep size

precice_dt = precice.initialize();
while (precice.isCouplingOngoing()){
	if(precice.isActionRequired(cowic)){
		saveOldState(); // save checkpoint
		precice.markActionFulfilled(cowic);
	}
        precice.readBlockVectorData(displID, vertexSize, vertexIDs, displacements);
	setDisplacements(displacements);
	dt = beginTimeStep(); // e.g. compute adaptive dt 
	dt = min(precice_dt, dt);
	computeTimeStep(dt);
	computeForces(forces);
	precice.writeBlockVectorData(forceID, vertexSize, vertexIDs, forces);
	precice_dt = precice.advance(dt);
	if(precice.isActionRequired(coric)){ // timestep not converged
		reloadOldState(); // set variables back to checkpoint
		precice.markActionFulfilled(coric);
	}
	else{ // timestep converged
		endTimeStep(); // e.g. update variables, increment time
	}
}
precice.finalize(); // frees data structures and closes communication channels
delete[] vertexIDs, forces, displacements;
turnOffSolver();
```

Note that the methods `saveOldState` and `reloadOldState` need to be provided by the solvers. At each time step, preCICE performs sub-iterations for implicit coupling, hence the solvers must be able to save the state at the current time step and reload it. The variables that need to be stored in a checkpoint depend highly on your solver. Storing complete volume data of all variables is the brute-force methods. Sometimes, however, it might be sufficient to only store boundary values.  

At this state, you can again test your adapted solver against a [solver dummy](https://github.com/precice/precice/tree/develop/examples/solverdummies). Make sure to adjust the config file for implicit coupling scheme:

```xml
[...]
    <coupling-scheme:serial-implicit>
      <participants first="FluidSolver" second="StructureSolver" />
      <max-time-windows value="10" />
      <time-window-size value="1.0" />
      <max-iterations value="15" />
      <relative-convergence-measure limit="1e-3" data="Displacements" mesh="StructureSolver"/>
      <exchange data="Forces" mesh="StructureMesh" from="FluidSolver" to="StructureSolver" />
      <exchange data="Displacements" mesh="StructureMesh" from="StructureSolver" to="FluidSolver"/>
    </coupling-scheme:serial-implicit>
[...]
```
## Initializing coupling data
As default values, preCICE assumes that all coupling variables are zero initially. For fluid-structure interaction, for example, this means that the structure is in its reference state. Sometimes, you want to change this behavior - for instance, you may want to restart your simulation. In this case, you can add the following optional method: 
```cpp
void initializeData()
```

Before jumping into the implementation, let's try to clarify the sequence of events in a serial and in a parallel coupling. In a serial coupling (without using this method), the second participant calls `initialize()` and (if it has to receive data) waits for the first participant to also reach `advance()`, in order to get the first data. In this sense, the second participant always gets initial data in a serial coupling. In order to force that the first participant receives data from the second, both participants need to call `initializeData()`. Compare this with Figure 33 (page 46) of [Benjamin Uekermann's dissertation](https://mediatum.ub.tum.de/doc/1320661/document.pdf):

[[images/serial-vs-parallel-coupling.png]]

Note that in a serial coupling, only the second participant can send data inside `initializeData()`. In parallel coupling, both participants can initialize data.

The high-level (user perspective) API of preCICE makes it possible to enable this feature at runtime, irrelevant of serial or parallel coupling configuration. To support this feature, we extend our example as follows:
```cpp
[...]

const std::string& cowid = precice::constants::actionWriteInitialData();

[...]

int displID = precice.getDataID("Displacements", meshID); 
int forceID = precice.getDataID("Forces", meshID); 
double* forces = new double[vertexSize*dim];
double* displacements = new double[vertexSize*dim];

[...]

precice_dt = precice.initialize();

if(precice.isActionRequired(cowid)){
	precice.writeBlockVectorData(forceID, vertexSize, vertexIDs, forces);
	precice.markActionFulfilled(cowid);
}

precice.initializeData();

while (precice.isCouplingOngoing()){
  [...]
``` 
Moreover, the configuration files need to be updated, depending on which coupling data we want to initialize (here an initial displacement).  
```xml
[...]
    <exchange data="Forces" mesh="StructureMesh" from="FluidSolver" to="StructureSolver" />
    <exchange data="Displacements" mesh="StructureMesh" from="StructureSolver" to="FluidSolver" initialize="yes"/>
[...]
```

## Defining mesh connectivity

So far, our coupling mesh is only a cloud of vertices. This is sufficient for most of the numerical methods that preCICE offers. For some features, however, also optional mesh connectivity is required, i.e. information on how the vertices are connected. The most important example is probably the `nearest-projection` mapping, where the mesh we project into needs mesh connectivity (for more information on this mapping method, look at the [mapping configuration page](Mapping-Configuration)). In 2D, mesh connectivity simply means to define edges between your vertices. In 3D, you need to define triangles (we are also working on support for quads, see [this issue](https://github.com/precice/precice/issues/153)). Triangles, we can either build up from edges or directly from vertices. 

```cpp
int setMeshEdge (int meshID, int firstVertexID, int secondVertexID);
void setMeshTriangle (int meshID, int firstEdgeID, int secondEdgeID, int thirdEdgeID);
void setMeshTriangleWithEdges (int meshID, int firstVertexID, int secondVertexID, int thirdVertexID);
```

`setMeshEdge` defines a mesh edge between two vertices and returns an edge ID.

`setMeshTriangle` defines a mesh triangle by three edges. 

`setMeshTriangleWithEdges` defines a mesh triangle by three vertices and also creates the edges in preCICE on the fly. Of course, preCICE takes care that no edge is defined twice. Please note that this function is computationally more expensive than `setMeshTriangle`. 

Important to know: If you do not configure any features in the preCICE configuration that require mesh connectivity, all these API functions are [no-ops](https://en.wikipedia.org/wiki/NOP_(code)). Thus, don't worry about performance.

The following code shows how mesh connectivity can be defined in our example. For sake of simplification, let's only define one triangle and let's assume that it consists of the first three vertices.   

```cpp

[...]

int* vertexIDs = new int[vertexSize];
precice.setMeshVertices(meshID, vertexSize, coords, vertexIDs); 
delete[] coords;

int edgeIDs[3];
edgeIDs[0] = precice.setMeshEdge(meshID, vertexIDs[0], vertexIDs[1]);
edgeIDs[1] = precice.setMeshEdge(meshID, vertexIDs[1], vertexIDs[2]);
edgeIDs[2] = precice.setMeshEdge(meshID, vertexIDs[2], vertexIDs[0]);

if(dim==3)
	precice.setMeshTriangle(meshID, edgeIDs[0], edgeIDs[1], edgeIDs[2]);

[...]

```


## Building an adapter in software development point of view

As you might have noticed, the example above is an intrusive way of writing an adapter -- the main solver routines are directly modified. Better alternatives exist. Depending on the participants' functionalities, you could either consider creating a separate class for the preCICE adapter (as applied e.g. in the [SU2 adapter](https://github.com/precice/su2-adapter)) or using a callback functionality provided by the solver (as applied e.g. in the [OpenFOAM adapter](https://github.com/precice/openfoam-adapter)). 

The diagram below summarizes these three different ways of using preCICE:

[[images/adapterSoftwarePerspective.png]]

The direct modification approach is what's been explained throughout this tutorial. It consists of directly modifying the solver code lines to couple with preCICE. This, however, is not an ideal approach since it requires changing of the solver source code, and you should try to avoid this to wherever possible to maintain a sustainable software development practice.

To minimize the lines of solver source code changes, you can create a separate class for the adapter. This adapter will be responsible for calling all the preCICE APIs, and from the solver source code you would only call the corresponding adapter class methods. As stated above, this approach is used e.g. for the SU2-adapter and explained in detail in [Alexander Rusch's thesis](https://www5.in.tum.de/pub/Rusch2016_BA.pdf). 

If the solver you are using provides a callback functionality you can separate the adapter even better from the code. You simply call the preCICE API from the callback. As stated above this is realized in the [OpenFOAM adapter](https://github.com/precice/openfoam-adapter) and is explained in detail in [Gerasimos Chourdakis' thesis](https://www5.in.tum.de/pub/Chourdakis2017_Thesis.pdf).


***

Don't forget to also have a look at the [definite API documentation](https://www.precice.org/doxygen/master/classprecice_1_1SolverInterface.html).  
