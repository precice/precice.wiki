Small scripts or programs that simplify your day. All located in `tools/`

* `compileAndTest.py` compiles preCICE and runs the test. Use `--help` to see what options are available.
* `plotEventTimings.py` makes a bar plot of the EventTimings terse output
* `EventTimings.py` parses the EventTimings log file (`precice-MySolver-eventTimings.log`, or `EventTimings.log` until preCICE 1.2.0).
* `rbfShape.py` calculates an appropriate RBF shape parameter for Gaussian basisfunctions
* `cad_converter` geometry parser to prepare CAD files for preCICE
* `livegraph` visualizes the coupling convergence etc. at runtime
* `structure0815` is a 6-dof rigid-body solver 
* `communication dummies` is a simple functionality test for the parallel communication of preCICE
* `mpi` are simple programs to test the setup of MPI communicators
* `solver proxies` are empty solvers that can be coupled via preCICE, e.g. to test a new adapter against them. Available in c++, c, and Fortran.
* `travis-install-dependencies` installs dependencies for Travis