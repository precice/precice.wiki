:telephone_receiver: Meet preCICE: [2nd community hour](https://precice.discourse.group/t/meet-precice-2nd-community-hour-videoconference-july-20-2020/267) on July 20, 2020 :woman_technologist: :earth_africa: :man_technologist:

:movie_camera: Did you miss the [1st preCICE Workshop](https://www.precice.org/preCICE2020/)? You can now find the recorded talks on [YouTube](https://www.youtube.com/channel/UCxZdSQdmDrheEqxq8g48t6A). :movie_camera:

***


Welcome to the preCICE Wiki! Here, we collect information for users. Information only relevant for developers is given in our [Doxygen documentation](http://xgm.de/precice/docs/). 

If you want to contact us or if have any question, please write to our [mailing list](https://mailman.informatik.uni-stuttgart.de/mailman/listinfo/precice) or in our [Gitter chat room](https://gitter.im/precice/Lobby). *Please include at least the `precice-config.xml` file whenever you ask for support!* Also, [give us some feedback](https://precice.typeform.com/to/IeiyKF)!

You don't know yet what preCICE is? Have a look at our [website](https://www.precice.org/), [our reference paper](http://www.sciencedirect.com/science/article/pii/S0045793016300974), [our literature guide](Literature-guide), or [these slides](https://github.com/precice/precice.github.io/blob/master/material/slides/preCICE_Slides.pdf).

Missing a feature? Maybe it is already on our [Roadmap](Roadmap)! If not, [tell us](https://www.precice.org/resources/#contact)!

***

## 1. Get preCICE

If you want to get preCICE on your Linux desktop, you may find [binary packages with our releases](https://github.com/precice/precice/releases).

If the binary packages are not enough for you, you can [build preCICE using CMake](https://github.com/precice/precice/wiki/Building:-Using-CMake), or explore [more options to get preCICE](Get-preCICE).

After installing preCICE, you may need to have a look at the page [Linking to preCICE](https://github.com/precice/precice/wiki/Linking-to-preCICE).

You can quickly check your installation using the bundled examples. Copy the folder `examples/` (e.g. from `usr/share/precice`) to a local directory and build and run one of our [solver dummies](https://github.com/precice/precice/tree/master/examples/solverdummies).

***

## 2. Getting started - Tutorials

If you are new to preCICE, we recommend that you start here (choose your style):
* Go to the cinema: [Web-based FSI tutorial](http://run.precice.org/)
* Hands on: [FSI on a 1D elastic tube](https://github.com/precice/precice/wiki/Example-for-FSI:-1D-elastic-tube)

Afterwards, depending on your interests, you may continue here:
### Heat Transfer
   * Partitioned heat equation
      * [FEniCS + FEniCS](https://github.com/precice/precice/wiki/Tutorial-for-solving-the-heat-equation-in-a-partitioned-fashion-using-FEniCS) (**new**)
### Conjugate Heat Transfer
   * Flow over a heated plate
      * [OpenFOAM + OpenFOAM](https://github.com/precice/openfoam-adapter/wiki/Tutorial-for-CHT:-Flow-over-a-heated-plate)
      * [OpenFOAM + FEniCS](https://github.com/precice/precice/wiki/Tutorial-for-CHT:-Flow-over-a-heated-plate-with-OpenFOAM-and-FEniCS) (**new**)
      * [OpenFOAM + Nutils](https://github.com/precice/tutorials/tree/master/CHT/flow-over-plate/buoyantPimpleFoam-nutils) (**new**)
      * [OpenFOAM + Code_Aster](https://github.com/precice/code_aster-adapter/wiki/Flow-over-plate-Code_Aster-Tutorial) (**new**) (steady-state case)
   * Shell-and-tubes heat exchanger
      * [OpenFOAM + CalculiX](Tutorial-for-CHT-with-OpenFOAM-and-CalculiX)
### Fluid-Structure Interaction
   * Perpendicular flap
      * [SU2 + CalculiX](FSI-tutorial)
      * [OpenFOAM + CalculiX](Tutorial-for-FSI-with-OpenFOAM-and-CalculiX) (**new**)
      * [OpenFOAM + deal.II](Tutorial-for-FSI-with-deal.II-and-OpenFOAM) (**new**)
      * [OpenFOAM + FEniCS](Tutorial-for-FSI-with-FEniCS-and-OpenFOAM) (*under construction*)
   * Cylinder with a flap
      * [OpenFOAM + CalculiX](Tutorial-for-FSI-with-OpenFOAM-and-CalculiX) (**new**)
      * [OpenFOAM + deal.II](Tutorial-for-FSI-with-deal.II-and-OpenFOAM) (**new**)
   * Three-dimensional expanding tube
      * [OpenFOAM + CalculiX](Tutorial-for-FSI-with-OpenFOAM-and-CalculiX) (**new**)
### Structure-Structure Coupling
   * Partitioned beam
      * [CalculiX + CalculiX](Tutorial-for-SSI-with-CalculiX) (**new**)

***

## 3. Configuration of preCICE
Find out more details on how to configure preCICE. 
* [Basics](Basic-Configuration)
   * [XML Reference](XML-Reference)
* [Mapping](Mapping-Configuration)
* [Communication](Communication-Configuration)
* [Coupling Scheme](Coupling-Scheme-Configuration)
   * [Multi-coupling](Multi-Coupling-Configuration)
   * [Mesh Exchange](Mesh-Exchange-Configuration)
* [Acceleration](Acceleration-Configuration)
* [Logging](Logging-Configuration)
* [Exports](Exports-Configuration)
* [Actions](Actions-Configuration)
* [Watchpoint](Watchpoint-Configuration)

For more information, have a look at our [literature guide](Literature-guide) and [publications](https://www.precice.org/publications/).

***

## 4. Using preCICE
If you want to set up your own coupled case, you should know about these basic features.
* [Using Tests](Tests)
* [Start a coupled simulation](Starting-a-Coupled-Simulation)
* [Output Files](Output-Files)
* [Tools](Tools-included-in-preCICE)
* [Restart](Restarting-a-Coupled-Simulation)
* [Performance Measurements](Performance-Measurements)

***

## 5. Troubleshooting
* [Problems running the tests](Tests#troubleshooting)
* [Problems with communication](Problems-with-Establishing-the-Communication)
* [Error while loading shared libraries: libprecice.so](https://github.com/precice/precice/wiki/Building#linking-precice)
* [preCICE error messages](Error-Messages)
* [Problems with language bindings](https://github.com/precice/precice/wiki/Non%E2%80%93standard-APIs#troubleshooting)

***

## 6. How to couple codes with preCICE
* [Available adapters](https://www.precice.org/codes/) (link to precice.org)
* [Adapter example](Adapter-Example)
* [C++ API (Doxygen)](http://xgm.de/precice/docs/develop/classprecice_1_1SolverInterface.html)
* [C++ Dummy Solver](https://github.com/precice/precice/tree/develop/examples/solverdummies/cpp)
* [Non-C++ APIs](Non–standard-APIs)
* [Managing timestep sizes](Adapter's-Time-Step-Sizes)
* [Initializing preCICE in an existing MPI environment](Initializing-preCICE-in-an-existing-MPI-environment)
* [Porting adapters from preCICE 1.x to 2.x](Porting-adapters-from-preCICE-1.x-to-2.x)

***

## 7. Information on numerical methods
For specific methods, we collected information here in the wiki. Nevertheless, we also recommend preCICE-related [publications](https://www.precice.org/publications/). Our [literature guide](Literature-guide) will help you start.
* [Manifold Mapping](Manifold-Mapping)
* [Quasi-Newton Acceleration Methods](Quasi-Newton-Acceleration-Methods)
   * [Generalized Broyden Acceleration (IMVJ)](https://github.com/precice/precice/wiki/Generalized-Broyden-Acceleration-(IMVJ))

***

