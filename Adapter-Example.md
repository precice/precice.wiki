## Step by step tutorial for building adapters
Do you want to build your own adapter? It is not so difficult if you *approach it step-by-step*! In this tutorial we will try to build an example adapter going through all steps. If you find this redundant you may simply move on to [summary of how to build an adapter](Adapter-example#implicit-coupling).

[Contact us](https://www.precice.org/resources/#contact) if you have any questions. Even if you don't have any questions, please let us know about your experience when your adapter is ready!

## Table of contents
* Step 1: [Preparing your fluid solver](Adapter-example#preparing-your-fluid-solver)
* Step 2: [Steering methods](Adapter-example#steering-methods)
* Step 3: [Mesh and data access](Adapter-example#mesh-and-data-access)
* Step 4: [Implicit Coupling](Adapter-example#implicit-coupling)

## Preparing your fluid solver

We will consider a fluid-structure interaction case. Note `solver` here refers to the simulation code and `participant` refers to the solver used for coupling.

The example is borrowed from the [thesis of Benjamin](https://mediatum.ub.tum.de/doc/1320661/document.pdf) (Section 2. An Introduction to preCICE), where you can find more detailed information. Some of the preCICE API will be briefly described in each steps, but for more detailed descriptions please refer to the actual [source code](https://github.com/precice/precice/blob/develop/src/precice/SolverInterface.hpp) and [thesis of Benjamin](https://mediatum.ub.tum.de/doc/1320661/document.pdf). The API of preCICE is available in all major scientific programming languages: `C++`, plain `C`, `Fortran 90/95`, `Fortran2003` and `Python`. In this tutorial, however, we will focus on `C++`. All the APIs reside in the namespace `precice`. For preCICE APIs in other languages please refer to this [link](https://github.com/precice/precice/wiki/Non%E2%80%93standard-APIs)

Generally you will be using at least two participants, but as a first step let's consider a single Physics solver. 

### Basic coupling interface
The API is located in `precice::SolverInterface`, and its constructor requires *solver name*, *rank*, and *size* of the current thread. The API function `configure` reads an xml file to configure the coupling features at run-time. 

## Steering methods
Once the basic preCICE interface is set up we can *steer* the behaviour of preCICE. The following APIs are introduced:

```cpp
double initialize();
double advance ( double computedTimestepLength ); 
void finalize();
```

`initialize` establishes communication channels, sets up data structures of preCICE, and returns the maximum timestep length the solver should compute next.

`advance` needs to be called after the computation of every timestep and it indicates the computed timestep to preCICE. It returns, again, the next maximum timestep size. More importantly, it applies mapping schemes, communicates coupling data, and computes fixed-point acceleration techniques.

`finalize` frees the preCICE data structures and closes communication channels.


The following code shows the most basic form of a coupling interface with steering methods.

```cpp
turnOnSolver(); //e.g. setup and partition mesh 

precice::SolverInterface precice("FluidSolver",rank,size); // constructor
precice.configure("precice-config.xml"); // configure coupling settings

double dt; // solver timestep size
double precice_dt; // maximum precice timestep size

precice_dt = precice.initialize();
while (not simulationDone()){ // time loop
	beginTimeStep(); // e.g. compute adaptive dt 
	dt = min(precice_dt, dt);
	computeTimeStep();
	precice_dt = precice.advance(dt);
	endTimeStep(); // e.g. update variables, increment time
}
precice.finalize(); // frees data structures and closes communication channels
turnOffSolver();
```
Note that `turnOnSolver`, `simulationDone`, `beginTimeStep`, `computeTimeStep`, `endTimeStep`, and `turnOffSolver` are not part of preCICE API but are solver functions presented for convenience. 

## Mesh and data access
Once the preCICE coupling interface has been set up you must provide preCICE coupling mesh information. Coupling meshes and their data fields are defined in the configuration xml file. Here we will discuss the preCICE APIs for accessing these data structures from the coupling interface. Mesh and coupling data are considered. The following list of APIs for mesh data access are introduced:

```cpp
int getMeshID (const std::string& meshName);
int setMeshVertex (int meshID, const double* position);
void setMeshVertices (int meshID, int size, double* positions, int* ids);
```

`getMeshID` returns the ID (or label) of participant's mesh.

`setMeshVertex` defines the actual vertex coordinate of a single mesh vertex and returns a vertex ID to reference this vertex.

`setMeshVertices` defines multiple vertices at once for performance reasons.

The following list of APIs for coupling data access are introduced:

```cpp
int getDataID (const std::string& dataName, int meshID);
void writeVectorData (int dataID, int vertexID, const double* value);
void writeBlockVectorData (int dataID, int size, int* vertexIDs, double* values);
```

`getDataID` returns the data ID (e.g. displacement, force, etc).

`writeVectorData` writes vector-valued data to the preCICE data structure.

`writeBlockVectorData` writes multiple vector-valued data a once for performance reasons. There are also `readVectorData` and `readBlockVectorData` methods, and they require same arguments.

preCICE distinguishes between scalar and vector valued data. For scalar valued data please refer to the [source code](https://github.com/precice/precice/blob/develop/src/precice/SolverInterface.hpp).

The following code shows how the mesh & data access APIs are incorporated.

```cpp
turnOnSolver(); //e.g. setup and partition mesh 

precice::SolverInterface precice("FluidSolver",rank,size); // constructor
precice.configure("precice-config.xml"); // configure coupling settings

int dim = precice.getDimension();
int meshID = precice.getMeshID("FluidMesh");
int vertexSize; // number of vertices at wet surface 
// determine vertexSize
double* coords = new double[vertexSize]; // coords of vertices at wet surface 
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
	beginTimeStep(); // e.g. compute adaptive dt 
	dt = min(precice_dt, dt);
	computeTimeStep();
	computeForces(forces);
	precice.writeBlockVectorData(forceID, vertexSize, vertexIDs, forces);
	precice_dt = precice.advance(dt);
	precice.readBlockVectorData(displID, vertexSize, vertexIDs, displacements);
	setDisplacements(displacements);
	endTimeStep(); // e.g. update variables, increment time
}
precice.finalize(); // frees data structures and closes communication channels
delete[] vertexIDs, forces, displacements;
turnOffSolver();
```

Note that `computeForces` and `setDisplacements` are solver functions, not part of preCICE API. Once your adapter reaches this point you may test your adapter against [proxy](https://github.com/precice/precice/tree/561f3657cf11029beab5aec41e5d350e6a141024/tools/solverproxies). Proxy test should also be possible after [Step 2](adapter-example#steering-methods).

## Implicit coupling
So far we've dealt with explicit coupling. Here we will move onto implicit coupling using auxiliary methods. preCICE offers various auxiliary methods for specific solver needs. For example, actions allow to trigger certain events. Using this auxiliary feature preCICE supports implicit coupling by reading and writing iteration checkpoints, and the solver(s) must provide methods for saving and loading checkpoints. The following APIs are introduced.

```cpp
bool isActionRequired(const std::string& action)
void fulfilledAction(const std::string& action)
const std::string& constants::actionReadIterationCheckpoint()
const std::string& constants::actionWriteIterationCheckpoint()
bool isCouplingOngoing()
```

`isActionRequired` inquires the necessity of a certain action. It takes a string argument to reference the action.

`fulfilledAction` tells preCICE the action is fulfilled. 

`isCouplingOngoing` lets preCICE steer the end of the coupled simulation

Methods in `precice::constants` namespace return a string to reference a specific action for implicit coupling.

The following code shows an example of an adapter with the steps above combined to enable implicit coupling.

```cpp
turnOnSolver(); //e.g. setup and partition mesh 

precice::SolverInterface precice("FluidSolver",rank,size); // constructor
precice.configure("precice-config.xml"); // configure coupling settings

const std::string& coric = precice::constants::actionReadIterationCheckpoint(); 
const std::string& cowic = precice::constants::actionWriteIterationCheckpoint();

int dim = precice.getDimension();
int meshID = precice.getMeshID("FluidMesh");
int vertexSize; // number of vertices at wet surface 
// determine vertexSize
double* coords = new double[vertexSize]; // coords of vertices at wet surface 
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
		precice.fulfilledAction(cowic);
	}
	beginTimeStep(); // e.g. compute adaptive dt 
	dt = min(precice_dt, dt);
	computeTimeStep();
	computeForces(forces);
	precice.writeBlockVectorData(forceID, vertexSize, vertexIDs, forces);
	precice_dt = precice.advance(dt);
	precice.readBlockVectorData(displID, vertexSize, vertexIDs, displacements);
	setDisplacements(displacements);
	if(precice.isActionRequired(coric)){ // timestep not converged
		reloadOldState(); // set variables back to checkpoint
		precice.fulfilledAction(coric);
	}
	else{ // timestep converged
		endTimeStep(); // e.g. update variables, increment time
	}
}
precice.finalize(); // frees data structures and closes communication channels
delete[] vertexIDs, forces, displacements;
turnOffSolver();
```

Note that the methods `saveOldState` and `reloadOldState` need to be provided by the solvers. At each time step preCICE performs sub-iterations for implicit coupling, hence the solvers must be able to save the state at current time step and reload it.