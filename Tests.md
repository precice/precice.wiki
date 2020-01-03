# Tests
The tests are implemented using the Boost Test unit testing framework. 

**Note `version < v2.0.0`:** If you want to use `compileAndTest.py` this page assumes that `testprecice` is available at `$PRECICE_ROOT/build/last/testprecice`, which used to be the default until preCICE 1.4.0. See also the page [Building: Using CMake](https://github.com/precice/precice/wiki/Building:-Using-CMake).

## Tests for preCICE users

### Testing a build
After building preCICE, we strongly suggest that you test it: You can do this by using `make test` (runs all tests) or `make test_base` (only some tests). You can also use `ctest`, which provides more options.

```
cd precice/build
make test
``` 

This executes all the boost tests on 4 MPI ranks.

Some MPI implementations such as OpenMPI do not allow oversubscription of cores by default. In case you run into issues on 2-Core machines, you can pass additional flags to disable this behaviour to `mpiexec` (e.g. `--oversubscribe`) via the CMake variable `PRECICE_CTEST_MPI_FLAGS` when configuring preCICE.

Apart from the screen output, running the tests will create the `precice/build/TestOutput` directory with several output files.

### Testing the installation
After installing preCICE, you can test the installed binary and libraries.

```
cd precice/build
make test_install
```

### Testing the installation (if you use `SCons`, `version < v2.0.0`)
After installing preCICE, you can test the installed binary and libraries.
You have to set the environment variable `PRECICE_ROOT` and start the binary `testprecice`. If you build preCICE with MPI, you have execute the binary with MPI and 4 ranks.

_Note: The tests produce a lot of output files. So be careful where you want to run them!_

**Test the binary packages:**
```
PRECICE_ROOT=/usr/share/precice mpirun -np 4 testprecice
```

**To for a different prefix:**
```
PRECICE_ROOT=<prefix>/share/precice mpirun -np 4 <prefix>/bin/testprecice
```

### Testing a build (if you use `SCons`, `version < v2.0.0`)
After building preCICE, we strongly suggest that you test it. Fortunately, there is a python 3 script that does this automatically for you!

Prerequisite: The environment variable `PRECICE_ROOT` needs to point to the preCICE root directory. Then run:

```
$PRECICE_ROOT/tools/compileAndTest.py -t
``` 

This executes all the boost tests on 4 MPI ranks. 

**Note `version < v1.1.0`:** Before preCICE v1.1.0, the `-t` option was named `-b`.

Apart from the screen output, this script will try to create the `$PRECICE_ROOT/tests/` directory with several output files.

## Tests for preCICE developers (if you use `SCons`, `version < v2.0.0`)

If you are a preCICE developer, you may prefer to use the `testprecice` binary directly, with the options you prefer:

`$PRECICE_ROOT/build/last/testprecice -x` runs boost test with colored output.

`$PRECICE_ROOT/build/last/testprecice -x -r detailed -t "*/*PetRadial*"` runs all PetRadial* tests from all test suites using colored output and detailed reporting.

## FAQ

* **How to configure logging for the tests?** Use a file `log.conf` as described in [[Logging-Configuration]].
* **How to get more information on the progress of the tests?** Use the option `-V` or even `-VV`, i.e. `ctest -V`. 
* **How to filter test cases?** Use the option `-R` for running a specific test or `-E` to exclude a test, i.e. `ctest -R Base`.

## FAQ (`version < v2.0.0`)

* **How to get more information on the progress of the tests?** If you use `compileAndTest.py` use e.g. the option `--log_level=unit_scope`.
* **How to filter test cases?** You may filter the test cases that are executed using Boost's `--run_test=""` option. You may specify specific test suites/cases (they are nested, separated by `/`), or use directly a tag (`@tag`), if available. You may exclude tests using `!` and you may use multiple filter, separated by `:`. See, for example, the [documentation for Boost 1.66](https://www.boost.org/doc/libs/1_66_0/libs/test/doc/html/boost_test/utf_reference/rt_param_reference/run_test.html) and the Troubleshooting section, below. Note that you may need to escape the `!` in your shell, like this: `\!`.

## Troubleshooting

### If tests (seem to) hang

You can use the `-V` option for verbose output (`ctest -V`). If the tests still seem to hang, remove the folder `precice-run` in `TestOutput/Base/`, where `Base` denotes the testsuite that hangs. Then try `ctest -V` again.

### Tests give warnings 

Don't worry if you see warnings, such as 
```
(0) 19:02:09 [mapping::NearestProjectionMapping]:131 in computeMapping: WARNING: 3D Mesh "InMesh" does not contain triangles. Nearest projection mapping will map to primitives of lower dimension.
``` 
Some tests are supposed to throw warnings. [We are currently working on a mechanism to catch and test those](https://github.com/precice/precice/issues/280).
### Known MPI Port test failures

There is a known error triggered when using OpenMPI (and maybe other MPI implementations, please [inform us](https://www.precice.org/resources/#contact)):

```
PACK-PMIX-VALUE: UNSUPPORTED TYPE 0
PMIX ERROR: ERROR in file src/server/pmix_server.c at line 1956
```

If you want to ignore this test case so that you can execute the rest of the tests, you can run `ctest -E MPI_Ports`.

**Note for `version < v2.0.0`, if you are using `compileAndTest.py`**
If you want to ignore this test case so that you can execute the rest of the tests, you can use the option `--run_test="\!@MPI_Ports"`.

A similar error message that can also be bypassed in the same way is:

```
ORTE_ERROR_LOG: Data unpack would read past end of buffer in file dpm_orte.c at line 406
```

### Known PETSc RBF test failures 

There is a [known error](https://github.com/precice/precice/issues/115) triggered when using PETSc RBF mapping in Ubuntu 17.10/18.04 and maybe other distributions [when using PETSc from the distributions repository](https://github.com/precice/precice/issues/115#issuecomment-438406529).

If you want to ignore this test suite so that you can execute the rest of the tests, you can run `make test_base`.

### Known TCP/IP test failures
Tests using TCP/IP sockets sometimes fail if run without network connection. [We are investigating the problem](https://github.com/precice/precice/issues/187). 

### Known mesh test failure
There is one mesh test that currently fails on Ubuntu 16.04, see [issue](https://github.com/precice/precice/issues/186).

### if you use `compileAndTest.py` `version < v2.0.0`

### Known PETSc RBF test failures 

There is a [known error](https://github.com/precice/precice/issues/115) triggered when using PETSc RBF mapping in Ubuntu 17.10/18.04 and maybe other distributions [when using PETSc from the distributions repository](https://github.com/precice/precice/issues/115#issuecomment-438406529).

If you want to ignore this test suite so that you can execute the rest of the tests, you can use the option `--run_test="\!MappingTests/PetRadialBasisFunctionMapping/Parallel/*"`.

#### Invalid path argument
If you get the following error:
```
Traceback (most recent call last):
File "./compileAndTest.py", line 53, in <module>
os.chdir(args.root)
TypeError: chdir: can't specify None for path argument
```
then most probably the `$PRECICE_ROOT` is not specified correctly. See the instructions above.

#### Version-related Python errors

If you get Python errors, make sure that you are using the correct python version. The `compileAndTest` script requires Python 3. Try running `python3 ./tools/compileAndTest [your arguments]`.