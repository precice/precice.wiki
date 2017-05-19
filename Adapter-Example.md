This adapter example should give you a first applied step on how to you use preCICE preparing a fluid solver for fluid-structure interaction. The example is borrowed from the [thesis of Benjamin](https://mediatum.ub.tum.de/doc/1320661/document.pdf), where you find more detailed information. Please note that the API of preCICE is also available in plain `C`, `Fortran 90/95`, `Fortran 2003`, and `Python`. 

```cpp
turnOnSolver(); //e.g. setup and partition mesh
precice::SolverInterface precice("FluidSolver",rank,size);
precice.configure("precice-config.xml");

const std::string& coric = precice::constants::actionReadIterationCheckpoint();
const std::string& cowic = precice::constants::actionWriteIterationCheckpoint();

int dim = precice.getDimension();
int meshID = precice.getMeshID("FluidMesh");
int vertexSize; // number of vertices at wet surface
// determine vertexSize
double[vertexSize*dim] coords; // coords of vertices at wet surface
// determine coordinates
int[vertexSize] vertexIDs;
precice.setMeshVertices(meshID, vertexSize, coords, vertexIDs);

int displID = precice.getDataID("Displacements", meshID);
int forceID = precice.getDataID("Forces", meshID);
double[vertexSize*dim] forces;
double[vertexSize*dim] displacements;

double dt; // solver timestep size
double precice_dt; // maximum precice timestep size

precice_dt = precice.initialize()
while (precice.isCouplingOngoing()){
  if(precice.isActionRequired(cowic)){
    saveOldState(); // save checkpoint
    precice.fulfilledAction(cowic)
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
    precice.fulfilledAction(coric)
  }
  else{ // timestep converged
    endTimeStep(); // e.g. update variables, increment time
  }
}
precice.finalize();
turnOffSolver();
```