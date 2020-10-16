[Wiki home](Home)

[Search the wiki](https://github.com/search/advanced?r=precice%2Fprecice&type=Wikis)

## 1. Get preCICE
* [Binary packages](https://github.com/precice/precice/releases)
* [Build with CMake](https://github.com/precice/precice/wiki/Building:-Using-CMake)
* [Linking to preCICE](https://github.com/precice/precice/wiki/Linking-to-preCICE)
* [Get preCICE from Spack](https://github.com/precice/precice/wiki/preCICE-with-Spack)
* [More options](Get-preCICE)
* [Dependencies](Dependencies)

## 2. Getting started - Tutorials

### Basics

<ul>
<li><a href="http://run.precice.org/">Web-based FSI tutorial</a></li>
<li><details><summary><a href="https://github.com/precice/precice/wiki/Example-for-FSI:-1D-elastic-tube">FSI: 1D elastic tube</a> (...)</summary>
<p>
<!-- We need the above p tag and a line break before we start formatting -->

* [Case description](https://github.com/precice/precice/wiki/1D-elastic-tube:-Case-Description)
* [Building](https://github.com/precice/precice/wiki/Building-the-1D-elastic-tube-example) 
* [Running](https://github.com/precice/precice/wiki/Running-the-1D-elastic-tube-example)
* [[experimental] using the Python API](https://github.com/precice/precice/wiki/1D-elastic-tube-using-the-Python-API)
</p>
</details></li>
</ul>

### HT: Heat equation

* [FEniCS (x2)](Tutorial-for-solving-the-heat-equation-in-a-partitioned-fashion-using-FEniCS)

### CHT: Flow over plate

<ul>
<li><details><summary><a href="https://github.com/precice/openfoam-adapter/wiki/Tutorial-for-CHT:-Flow-over-a-heated-plate">OpenFOAM (x2)</a> (...)</summary>
<p>
<!-- We need the above p tag and a line break before we start formatting -->

* [OpenFOAM setup (fluid)](https://github.com/precice/openfoam-adapter/wiki/OpenFOAM-setup-(fluid))
* [OpenFOAM setup (solid)](https://github.com/precice/openfoam-adapter/wiki/OpenFOAM-setup-(solid))
* [Running the coupled simulation](https://github.com/precice/openfoam-adapter/wiki/Running-the-simulation)
* [Visualizing the results](https://github.com/precice/openfoam-adapter/wiki/Visualization)
</p>
</details></li>

<li><a href="https://github.com/precice/precice/wiki/Tutorial-for-CHT:-Flow-over-a-heated-plate-with-OpenFOAM-and-FEniCS">OpenFOAM|FEniCS</a></li>
<li><a href="https://github.com/precice/tutorials/tree/master/CHT/flow-over-plate/buoyantPimpleFoam-nutils">OpenFOAM|Nutils</a></li>
<li><a href="https://github.com/precice/code_aster-adapter/wiki/Flow-over-plate-Code_Aster-Tutorial">OpenFOAM|Code_Aster</a></li>
</ul>

### CHT: Heat exchanger

<ul>
<li><details><summary><a href="https://github.com/precice/precice/wiki/Tutorial-for-CHT-with-OpenFOAM-and-CalculiX">OpenFOAM|CalculiX</a> (...)</summary>
<p>
<!-- We need the above p tag and a line break before we start formatting -->

* [Solver configuration](https://github.com/precice/precice/wiki/Solver-configuration-for-CHT-with-OpenFOAM-and-CalculiX)
</p>
</details></li>
</ul>

### FSI: Perpendicular flap

<ul>
<li><details><summary><a href="FSI-tutorial">SU2|CalculiX</a> (...)</summary>
<p>
<!-- We need the above p tag and a line break before we start formatting -->

* [Setup of fluid simulation with SU2](SU2_setup)
* [Setup of FEM simulation with CalculiX](CalculiX_setup)
* [Setup of coupled simulation with preCICE](preCICE_setup)
* [Running the coupled simulation](simulation)
* [Visualizing the results](Visualization)
</p>
</details></li>

<li><a href="https://github.com/precice/precice/wiki/Tutorial-for-FSI-with-OpenFOAM-and-CalculiX">OpenFOAM|CalculiX</a></li>
</ul>

* [OpenFOAM|deal.II](Tutorial-for-FSI-with-deal.II-and-OpenFOAM#perpendicular-flap)
* [OpenFOAM|FEniCS](https://github.com/precice/precice/wiki/Tutorial-for-FSI-with-FEniCS-and-OpenFOAM#perpendicular-flap)

### FSI: Cylinder with flap

* [OpenFOAM|CalculiX](Tutorial-for-FSI-with-OpenFOAM-and-CalculiX)
* [OpenFOAM|deal.II](Tutorial-for-FSI-with-deal.II-and-OpenFOAM#cylinder-with-a-flap)
* [OpenFOAM|FEniCS](https://github.com/precice/precice/wiki/Tutorial-for-FSI-with-FEniCS-and-OpenFOAM#fsi3-cylinder-with-a-flap)

### SSI: Partitioned beam

* [CalculiX (x2)](Tutorial-for-SSI-with-CalculiX)


## 3. Configuration of preCICE
* [Basics](Basic-Configuration)
    * [XML reference](XML-Reference)
* [Mapping](Mapping-Configuration)
* [Communication](Communication-Configuration)
* [Coupling Scheme](Coupling-Scheme-Configuration)
    * [Multi Coupling](Multi-Coupling-Configuration)
    * [Mesh Exchange Configuration](Mesh-Exchange-Configuration) 
* [Acceleration](Acceleration-Configuration)
* [Logging](Logging-Configuration)
* [Export](Exports-Configuration)
* [Action](Actions-Configuration)
* [Watchpoint](Watchpoint-Configuration)

## 4. Using preCICE
* [Using tests](Tests)
* [Start a coupled simulation](Starting-a-Coupled-Simulation)
* [Output files](Output-Files)
* [Tools](Tools-included-in-preCICE)
* [Restart](Restarting-a-Coupled-Simulation)
* [Performance Measurements](Performance-Measurements)

## 5. Troubleshooting
* [Problems running the tests](Tests#troubleshooting)
* [Problems with communication](Problems-with-Establishing-the-Communication)
* [Error while loading shared libraries: libprecice.so](Building#linking-precice)
* [preCICE error messages](Error-Messages)
* [Problems with language bindings](https://github.com/precice/precice/wiki/Non%E2%80%93standard-APIs#troubleshooting)

## 6. How to couple codes with preCICE
* [Available adapters](https://www.precice.org/codes/)
* [Adapter Example](Adapter-Example)
* [C++ API](https://www.precice.org/doxygen/master/classprecice_1_1SolverInterface.html)
* [C++ Dummy Solver](https://github.com/precice/precice/tree/develop/examples/solverdummies/cpp)
* [Non-C++ APIs](https://github.com/precice/precice/wiki/Non%E2%80%93standard-APIs)
* [Managing timestep sizes](Adapter's-Time-Step-Sizes)
* [Initializing preCICE in an existing MPI environment](Initializing-preCICE-in-an-existing-MPI-environment)
* [Dealing with distributed meshes](https://github.com/precice/precice/wiki/Dealing-with-distributed-meshes)
* [Porting adapters from preCICE 1.x to 2.x](Porting-adapters-from-preCICE-1.x-to-2.x)

## 7. Information on numerical methods
* [Literature guide](Literature-guide)
* [Manifold mapping](Manifold-Mapping)
* [Quasi-Newton acceleration methods](Quasi-Newton-Acceleration-Methods)
    * [Generalized Broyden Acceleration (IMVJ)](Generalized-Broyden-Acceleration-(IMVJ))

