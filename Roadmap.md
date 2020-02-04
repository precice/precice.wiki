preCICE applies [Semantic Versioning](https://semver.org/), introducing new functionality in minor and major releases.

In this page you can find information about features that we plan to introduce in next releases. This is not meant to be a strict schedule, but rather a hint on the directions that preCICE is heading towards. He also have a few [issue milestones](https://github.com/precice/precice/milestones), which are updated more often. Issues and work packages of bigger features are generally grouped in [projects](https://github.com/precice/precice/projects).

If you are looking for features introduced already in the past, have a look at our [Changelog](https://github.com/precice/precice/blob/develop/CHANGELOG.md).

## Mid-future (preCICE 2.x or later)
* **3D-1D and 3D-2D data mapping**, e.g. to couple a 3D fluid solver with a 1D model.  
* **Parallel Initialization** Currently, we perform the mesh initialization in preCICE in a gather-scatter approach: The communicated mesh is gathered on one side and scattered on the other. This limits the size of the coupling mesh and the scalability (for very large cases). We plan to replace this technique with a two-level approach: Exchanging bounding boxes first and do a parallel mesh initialization afterwards. Ultimately, this will also allow to handle dynamically changing meshes efficiently. This feature was introduced in preCICE v2.0, but is currently switched off by default.
* There are even more features coming, stay tuned!

## Long-term (preCICE 3.x or later)
* Support for **dynamic adaptive meshes**.
* **Consistent time interpolation**, to correctly treat multiscale scenarios with large differences in the respective timestep size of the participating solvers and higher order time stepping schemes. Currently a loss of accuracy and stability can be observed.
* There are even more features coming, stay tuned!


## Adapter-related plans
* **Fluid-fluid module for the OpenFOAM adapter.** This will allow to couple different fluid solvers with each other.