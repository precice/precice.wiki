# Tests
The tests are implemented using the Boost Test unit testing framework.

## Running
**Currently boost tests MUST be run from ./tests directory!** More exactly: A directory that is a sibling to `./src`.

`python ../tools/compileAndTest.py -b` runs all boost tests on 4 MPI ranks. Add `-u -i` to also run tarch unit and integration tests.

`../build/last/testprecice -x` runs boost test with colored output.

` ../build/last/testprecice -x -r detailed -t "*/*PetRadial*"` runs all PetRadial* tests from all test suites using colored output and detailed reporting.


## FAQ
* **How to configure logging for the tests?** Use a file ```log.conf``` as described in [[Logging]].