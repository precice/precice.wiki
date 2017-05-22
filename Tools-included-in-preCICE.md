Small scripts or programs that simplify your day. All located in `tools/`

* `compileAndTest.py` compiles preCICE and runs the test. Use --help to see what options are available.
* `plotEventTimings.py` Make a bar plot of the EventTimings terse output
* `EventTimings.py` Parses the EventTimings.log file.
* `rbfShape.py` Calculates an appropriate RBF shape parameter for Gaussian basisfunctions
* `cad_converter` Geometry parser to prepare CAD files for preCICE
* `livegraph` Visualization of coupling convergence etc. at runtime
* `structure0815` A 6-dof rigid-body solver 
* `communication dummies` A simple functionality test for the parallel communication of preCICE
* `mpi` Simple programs to test the setup of MPI communicators
* `solver proxies` Empty solvers that can be coupled via preCICE, e.g. to test a new adapter against them. Available in `c++, c, and Fortran`.
* `travis-install-dependencies` Install dependencies for Travis