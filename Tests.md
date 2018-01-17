# Tests
The tests are implemented using the Boost Test unit testing framework.

## Tests for preCICE users
After building preCICE, we strongly suggest that you test it. Fortunately, there is a python 3 script that does this automatically for you!

Prerequisite: The environment variable `PRECICE_ROOT` needs to point to the preCICE root directory. Then run:

```
$PRECICE_ROOT/tools/compileAndTest.py -b
``` 

This executes all the boost tests on 4 MPI ranks. Add `-u -i` to also run tarch unit and integration tests.

Apart from the screen output, this script will try to create the `$PRECICE_ROOT/tests/` directory with several output files.

## Tests for preCICE developers

If you are a preCICE developer, you may prefer to use the `testprecice` binary directly, with the options you prefer:

`$PRECICE_ROOT/build/last/testprecice -x` runs boost test with colored output.

`$PRECICE_ROOT/build/last/testprecice -x -r detailed -t "*/*PetRadial*"` runs all PetRadial* tests from all test suites using colored output and detailed reporting.


## FAQ
* **How to configure logging for the tests?** Use a file ```log.conf``` as described in [[Logging]].