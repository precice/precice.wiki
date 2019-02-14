Welcome to the preCICE Wiki! Here, we collect information for users. Information only relevant for developers is given in our [Doxygen documentation](http://xgm.de/precice/docs/). 

If you want to contact us or if have any question, please write to our [mailing list](https://mailman.informatik.uni-stuttgart.de/mailman/listinfo/precice) or in our [Gitter chat room](https://gitter.im/precice/Lobby). *Please include at least the `precice-config.xml` file whenever you ask for support!* Also, [give us some feedback](https://precice.typeform.com/to/IeiyKF)!

You don't know yet what preCICE is? Have a look at our [website](https://www.precice.org/), [our reference paper](http://www.sciencedirect.com/science/article/pii/S0045793016300974), or [these slides](https://github.com/precice/precice.github.io/blob/master/material/slides/preCICE_Slides.pdf).

Missing a feature? Maybe it is already on our [Roadmap](Roadmap)! If not, [tell us](https://www.precice.org/resources/#contact)!

***

## 1. Building preCICE

* [Building on Linux with SCons](Building)
* [Building on Linux with CMake](https://github.com/precice/precice/wiki/Building:-Using-Cmake) (experimental)
* [Installing using Spack](https://github.com/precice/precice/wiki/preCICE-with-Spack) (from our community)
* [Installing preCICE using EasyBuild](https://github.com/easybuilders/easybuild-easyconfigs/pull/7532) (from our community)

If you want to use preCICE, you are currently required to build preCICE yourself (binary packages are [expected soon](https://github.com/precice/precice/issues/125)). To do this, please follow our [general building guidelines](Building). Most users and also most developers use preCICE under Linux. Some also use macOS. Both systems are, therefore, actively tested and should work smoothly. We also had already Windows users. Building on Windows is possible, but requires a little bit more effort. A successful Windows user documented his steps [here](mingw-(Windows-version)).     

If you are still a Linux novice, building preCICE might take some time. Please be patient, it's worth the trouble! If you have consistent problems, please [let us know](https://www.precice.org/resources/#contact). Nevertheless, you might be keen to hear that we are currently working on binary distributions of preCICE.

For specific supercomputing platforms, we give special guidelines:
* [MAC-Cluster](mac_cluster) (various architectures, Munich)
* [SuperMUC](SuperMUC) (Lenovo/Intel, Munich)
* [MareNostrum](MareNostrum) (Lenovo/Intel, Barcelona)
* [Hazel Hen](Hazel-Hen) (Cray/Intel, Stuttgart)

Additionally, we are experimenting with the following:
* [Building on macOS](macOS) (experimental)
* [Building on Windows](mingw-(Windows-version)) (experimental)

***

## 2. Getting started - Tutorials
If you are new to preCICE, we recommend our [web-based, interactive tutorial](http://run.precice.org/) and then a simple [1D FSI Example](1D-Example), which gives step-by-step instructions for a first coupled simulation.

Afterwards, you can work through real scenarios using well-known free/open-source solvers:
* [Partitioned heat equation with FEniCS](https://github.com/precice/tutorials/tree/master/HT/partitioned-heat/fenics-fenics) (README.md file)
* [Conjugate Heat Transfer with OpenFOAM](https://github.com/precice/openfoam-adapter/wiki/Tutorial-for-CHT:-Flow-over-a-heated-plate): Flow above a heated plate
* [Conjugate Heat Transfer with OpenFOAM and FEniCS](https://github.com/precice/tutorials/tree/master/CHT/flow-over-plate/buoyantPimpleFoam-fenics) (README.md file)
* [Conjugate Heat Transfer with OpenFOAM and CalculiX](Tutorial-for-CHT-with-OpenFOAM-and-CalculiX): Flow in a shell-and-tube heat exchanger
* [Fluid-Structure Interaction with SU2 and CalculiX](FSI-tutorial): Flow in a channel with an elastic flap. [Try it also in your browser](http://run.precice.org/).
* [Fluid-Structure Interaction with OpenFOAM and CalculiX](Tutorial-for-FSI-with-OpenFOAM-and-CalculiX) (**new**): Flow in a channel with an elastic flap, either perpendicular, or parallel to the flow and attached to a cylinder.
* [Structure-Structure coupling with CalculiX](https://github.com/precice/precice/wiki/Tutorial-for-SSI-with-CalculiX) (**new**)

***

## 3. Configuration of preCICE
Find out more details on how to configure preCICE. 
* [Basics](Basic-Configuration)
* [Mapping](Mapping-Configuration)
* [Communication](Communication-Configuration)
* [Coupling Scheme](Coupling-Scheme-Configuration)
   * [Multi-coupling](Multi-Coupling-Configuration)
* [Post-Processing](Post-Processing-Configuration)
* [Logging](Logging-Configuration)
* [Exports](Exports-Configuration)
* [Actions](Actions-Configuration)
* [Watchpoint](Watchpoint-Configuration)

For more information, have a look at our [literature guide](Literature-guide) and [publications](https://www.precice.org/publications/).

***

## 4. Using preCICE
If you want to set up your own coupled case, you should know about these basic features.
* [Using Tests](Tests)
* [Output Files](Output-Files)
* [Tools](Tools-included-in-preCICE)
* [Restart](Restarting-a-Coupled-Simulation)

***

## 5. Troubleshooting
* [Problems running the tests](Tests#troubleshooting)
* [Problems with communication](Problems-with-Establishing-the-Communication)
* [Error while loading shared libraries: libprecice.so](https://github.com/precice/precice/wiki/Building#linking-precice)
* [preCICE error messages](Error-Messages)

***

## 6. How to couple codes with preCICE
* [Available adapters](https://www.precice.org/codes/) (link to precice.org)
* [Adapter example](Adapter-Example)
* [C++ API (Doxygen)](http://xgm.de/precice/docs/develop/classprecice_1_1SolverInterface.html)
* [C++ Dummy Solver](https://github.com/precice/precice/tree/develop/tools/solverdummies/cpp)
* [Non-C++ APIs](Non–standard-APIs)
* [Managing timestep sizes](Adapter's-Time-Step-Sizes)
* [Initializing preCICE in an existing MPI environment](Initializing-preCICE-in-an-existing-MPI-environment)

***

## 7. Information on numerical methods
For specific methods, we collected information here in the wiki. Nevertheless, we also recommend preCICE-related [publications](https://www.precice.org/publications/). Our [literature guide](Literature-guide) will help you start.
* [Manifold Mapping](Manifold-Mapping)
* [Quasi-Newton Post-Processing Methods](Quasi-Newton-Post-Processing-Methods)

***

## Deprecated pages
* [Symmetric Mesh Treatment](Symmetric_Mesh_Treatment)
