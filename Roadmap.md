preCICE applies [Semantic Versioning](https://semver.org/), introducing new functionality in minor and major releases.

In this page you can find information about features that we plan to introduce in next releases. This is not meant to be a strict schedule, but rather a hint on the directions that preCICE is heading towards.

If you are looking for features introduced already in the past, have a look at our [Changelog](https://github.com/precice/precice/blob/develop/CHANGELOG.md).

## Mid-future (preCICE 1.x and adapters)
* **Debian package** for preCICE (scheduled for summer 2018, see [#125](https://github.com/precice/precice/issues/125)). This will first target Ubuntu 18.04 and is mainly held behind because of [#115](https://github.com/precice/precice/issues/115). We are also experimenting with package managers such as [Conda](https://github.com/precice/precice/tree/develop/tools/anaconda_building) and [Spack](https://spack.io/), as well as with [CMake](https://github.com/precice/precice/blob/develop/CMakeLists.txt). 
* **FSI module for the OpenFOAM adapter** (scheduled for June 2018). For latest news, look at the [issue](https://github.com/precice/openfoam-adapter/issues/7). 
* **Structure-structure coupling with CalculiX**, e.g. the linear with the non-linear solver. 
* **Fluid-fluid module for the OpenFOAM adapter.** This will allow to couple different fluid solvers with each other.
* Use **single MPI inter-communicator**, instead of multiple ones for communication between participants.

## Long-term (preCICE 2.x or later)
* **3D-1D and 3D-2D data mapping**, e.g. to couple a 3D fluid solver with a 1D model.  
* **Parallel Initialization** Currently, we perform the mesh initialization in preCICE in a gather-scatter approach: The communicated mesh is gathered on one side and scattered on the other. This limits the size of the coupling mesh and the scalability (for very large cases). We plan to replace this technique with a two-level approach: Exchanging bounding boxes first and do a parallel mesh initialization afterwards. Ultimately, this will also allow to handle dynamically changing meshes efficiently.  
* **Consistent time interpolation**, to correctly treat multiscale scenarios with large differences in the respective timestep size of the participating solvers and higher order time stepping schemes. Currently a loss of accuracy and stability can be observed.