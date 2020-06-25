🚧 **This page is under construction** 🚧 

As preCICE is designed for HPC, adapter developers often have to deal with distributed meshes. Note that there is no "golden bullet". Depending on the API of the adapted solver and the parallalization approach different strategies might work. Therefore, in the following we want to give examples how one can deal with distributed meshes.

## General Setup

We will focus on distributed meshes as they are often used in parallelized finite element codes, such as FEniCS or deal.II. In a distributed memory parallelization, the ranks usually only own a fraction of the mesh. At the interface between two partitions of the mesh this usually leads to the definition of "ghost layers", where vertices or elements owned by one rank have to be communicated to another one in order to make sure that all the information needed for the computations is available. 

This setup is not only relevant for the internal degrees of freedom, but also for the coupling mesh of preCICE: The ranks have to call `precice::setMeshVertex(...)` or `precice::setMeshVertices(...)` to define the coupling mesh. In the following we want to discuss strategies how preCICE can be used in such a situation and how we can deal with "ghost vertices".

## Define two separate meshes as `read_mesh` and `write_mesh`

We create a `write_mesh` where we call `precice::setMeshVertex(...)` *only* for the vertices owned by the rank. We do no add "ghost vertices" to the `write_mesh`, since they are owned by another rank and only the rank having ownership is allowed to write values (e.g. via `precice::writeBlockScalarData(...)`) to that mesh. 

Additionally, we create a `read_mesh`, where we call `precice::setMeshVertex(...)` for vertices owned by the rank *and* "ghost vertices". This allows the rank to read the values for "ghost vertices", if required (e.g. via `precice::readBlockScalarData(...)`).

Discussion of this approach:

* We have to deal with two meshes.
* `precice-config.xml` becomes more complex than for the serial case.
* preCICE is used for taking care of the "ghost layer", when it comes to coupling.

## Use a single `mesh` and duplicate ghost vertices

Each rank can only access the vertices that it has previously defined. Therefore, in this approach we have to call `precice::setMeshVertex(...)` for all vertices owned by the rank *and* "ghost vertices", since we will have to read coupling data from "ghost vertices". Note that we will additionally have to write data to "ghost vertices", even though, the rank does per definition not own the "ghost vertices". Here, it becomes especially important to make sure that the values written by the rank that owns the vertices and the rank(s) where the vertices are only "ghost vertices" are consistent, otherwise problems will occur.

Discussion of this approach:

* Only one mesh.
* Same `precice-config.xml` as for serial case.
* Duplication of "ghost vertices" with possible inconsistencies.

## Use a single `mesh` and communicate ghost vertices inside adapter

In this approach we do not define "ghost vertices" in preCICE, but only the vertices owned by the rank. Therefore, each vertex is defined only once via `precice::setMeshVertex(...)`. The rank that owns the vertices uses the read and write functions of preCICE (`precice::readBlockScalarData(...)` and `precice::writeBlockScalarData(...)`) to update the coupling data on the mesh. For "ghost vertices" on the coupling mesh, we have to implement another layer of communication (after the "owned" vertices are up-to-date) inside the adapter using the API of the solver to synchronize the data on the "ghost vertices".

Discussion of this approach:

* Only one mesh.
* Same `precice-config.xml` as for serial case.
* Solver API required to communicate values of "ghost vertices".