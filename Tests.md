# Tests
The tests are implemented using the Boost Test unit testing framework.

## Running
Prerequisite: The environment variable `PRECICE_ROOT` needs to point to the preCICE root directory. 

`python ../tools/compileAndTest.py -b` runs all boost tests on 4 MPI ranks. Add `-u -i` to also run tarch unit and integration tests.

`../build/last/testprecice -x` runs boost test with colored output.

` ../build/last/testprecice -x -r detailed -t "*/*PetRadial*"` runs all PetRadial* tests from all test suites using colored output and detailed reporting.


## FAQ
* **How to configure logging for the tests?** Use a file ```log.conf``` as described in [[Logging]].