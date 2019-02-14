[Wiki home](Home)

## 1. Building preCICE
* [Dependencies](Dependencies)
* [Build preCICE](Building)
<details>
<summary>Special cases (...)</summary><p>
<!-- We need the above p tag and a line break before we start formatting -->

   * [MAC-Cluster](mac_cluster)
   * [SuperMUC](SuperMUC)
   * [MareNostrum](MareNostrum)
   * [Hazel Hen](Hazel-Hen)
   * [macOS](macOS)
   * [Windows](mingw-(Windows-version))

</p>
</details></li>


## 2. Getting started with preCICE

### First contact

<ul>
<li><a href="http://run.precice.org/">Web-based FSI tutorial</a></li>
<li><details><summary><a href="https://github.com/precice/precice/wiki/Example-for-FSI:-1D-elastic-tube">FSI on a 1D elastic tube</a> (...)</summary>
<ul><p>
<!-- We need the above p tag and a line break before we start formatting -->

  * [Case description](https://github.com/precice/precice/wiki/1D-elastic-tube:-Case-Description)
  * [Building](https://github.com/precice/precice/wiki/Building-the-1D-elastic-tube-example) 
  * [Running](https://github.com/precice/precice/wiki/Running-the-1D-elastic-tube-example)
  * [[experimental] using the Python API](https://github.com/precice/precice/wiki/1D-elastic-tube-using-the-Python-API)
</p></ul>
</details></li>
</ul>

### HT: heat equation

* [FEniCS + FEniCS](Tutorial-for-solving-the-heat-equation-in-a-partitioned-fashion-using-FEniCS)

### CHT: Flow over plate

<ul>
<li><details><summary><a href="https://github.com/precice/openfoam-adapter/wiki/Tutorial-for-CHT:-Flow-over-a-heated-plate">OpenFOAM + OpenFOAM</a> (...)</summary>
<ul><p>
<!-- We need the above p tag and a line break before we start formatting -->

* [OpenFOAM setup (fluid)](https://github.com/precice/openfoam-adapter/wiki/OpenFOAM-setup-(fluid))
* [OpenFOAM setup (solid)](https://github.com/precice/openfoam-adapter/wiki/OpenFOAM-setup-(solid))
* [Running the coupled simulation](https://github.com/precice/openfoam-adapter/wiki/Running-the-simulation)
* [Visualizing the results](https://github.com/precice/openfoam-adapter/wiki/Visualization)
</p></ul>
</details></li>

<li><a href="https://github.com/precice/precice/wiki/Tutorial-for-CHT:-Flow-over-a-heated-plate-with-OpenFOAM-and-FEniCS">OpenFOAM + FEniCS</a></li>
</ul>

### CHT: Heat exchanger

<ul>
<li><details><summary><a href="https://github.com/precice/precice/wiki/Tutorial-for-CHT-with-OpenFOAM-and-CalculiX">OpenFOAM + CalculiX</a> (...)</summary>
<ul><p>
<!-- We need the above p tag and a line break before we start formatting -->

* [Solver configuration](https://github.com/precice/precice/wiki/Solver-configuration-for-CHT-with-OpenFOAM-and-CalculiX)
</p></ul>
</details></li>
</ul>

### FSI: Perpendicular flap

<ul>
<li><details><summary><a href="https://github.com/precice/openfoam-adapter/wiki/FSI with SU2 and CalculiX">SU2 + CalculiX</a> (...)</summary>
<ul><p>
<!-- We need the above p tag and a line break before we start formatting -->

* [Setup of fluid simulation with SU2](SU2_setup)
* [Setup of FEM simulation with CalculiX](CalculiX_setup)
* [Setup of coupled simulation with preCICE](preCICE_setup)
* [Running the coupled simulation](simulation)
* [Visualizing the results](Visualization)
</p></ul>
</details></li>

<li><a href="https://github.com/precice/precice/wiki/Tutorial-for-FSI-with-OpenFOAM-and-CalculiX">OpenFOAM + CalculiX</a></li>
</ul>

### FSI: Cylinder with flap

* [OpenFOAM + CalculiX](Tutorial-for-FSI-with-OpenFOAM-and-CalculiX)

### SSI: Partitioned beam

* [CalculiX + CalculiX](Tutorial-for-SSI-with-CalculiX)





## 3. Configuration of preCICE
* [Basics](Basic-Configuration)
    * [XML reference](XML-Reference)
* [Mapping](Mapping-Configuration)
* [Communication](Communication-Configuration)
* [Coupling Scheme](Coupling-Scheme-Configuration)
    * [Multi Coupling](Multi-Coupling-Configuration) 
* [Post-Processing](Post-Processing-Configuration)
* [Logging](Logging-Configuration)
* [Export](Exports-Configuration)
* [Action](Actions-Configuration)
* [Watchpoint](Watchpoint-Configuration)

## 4. Using preCICE
* [Using tests](Tests)
* [Output files](Output-Files)
* [Tools](Tools-included-in-preCICE)
* [Restart](Restarting-a-Coupled-Simulation)

## 5. Troubleshooting
* [Problems running the tests](Tests#troubleshooting)
* [Problems with communication](Problems-with-Establishing-the-Communication)
* [Error while loading shared libraries: libprecice.so](Building#linking-precice)
* [preCICE error messages](Error-Messages)

## 6. How to couple codes with preCICE
* [Available adapters](https://www.precice.org/codes/)
* [Adapter Example](Adapter-Example)
* [C++ API (Doxygen)](http://xgm.de/precice/docs/develop/classprecice_1_1SolverInterface.html)
* [C++ Dummy Solver](https://github.com/precice/precice/tree/develop/tools/solverdummies/cpp)
* [Non-C++ APIs](https://github.com/precice/precice/wiki/Non%E2%80%93standard-APIs)
* [Managing timestep sizes](Adapter's-Time-Step-Sizes)
* [Initializing preCICE in an existing MPI environment](Initializing-preCICE-in-an-existing-MPI-environment)

## 7. Information on numerical methods
* [Literature guide](Literature-guide)
* [Manifold mapping](Manifold-Mapping)
* [Quasi-Newton post-processing methods](Quasi-Newton-Post-Processing-Methods)
    * [Generalized Broyden Post-Processing (IMVJ)](Generalized-Broyden-Post-Processing-(IMVJ))

