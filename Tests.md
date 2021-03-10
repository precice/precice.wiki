# Tests

:information_source: This page was moved to [our website](https://www.precice.org/installation-source-testing.html) and much of the troubleshooting information here should not be needed anymore since preCICE v2.1 and v2.2. The information here will be retired soon. Please let us know if you could not find something on the new documentation.

____

preCICE is [extensively tested](https://codecov.io/gh/precice/precice) with until and integration tests implemented with the Boost Test unit testing framework. These tests run automatically for every commit, while every night we also run [system tests](https://github.com/precice/systemtests) to check for regressions in complete simulations.

If you are only using preCICE, tests can still be useful for you to check that preCICE works correctly with the dependencies on your system, as well as testing that preCICE is correctly installed. We do our best so that these tests always work. If you encounter any issue, please [let us know](https://www.precice.org/resources/#contact).

## Testing a build
After building preCICE, we strongly suggest that you test it: You can do this by using `make test` (runs all tests):

```bash
cd precice/build
make test
``` 
This executes all the boost tests on 4 MPI ranks (and this requires that you have built preCICE as a shared library).

**Too few cores?** Some MPI implementations such as OpenMPI do not allow oversubscription of cores by default. In case you run into issues on 2-Core machines, you can pass additional flags to disable this behaviour to `mpiexec` (e.g. `--oversubscribe`) via the CMake variable `PRECICE_CTEST_MPI_FLAGS` when configuring preCICE.
You can also enable OpenMPI oversubscription using the following environment variable: `export OMPI_MCA_rmaps_base_oversubscribe=1`.

Apart from `make test`, you can alternatively use `make test_base` (only some tests, more details) or `ctest` (more options).

Apart from the screen output, running the tests will create the `precice/build/TestOutput` directory with several output files.

### More options with ctest

Running `make test` is the easiest way to run the tests, which uses `ctest` under the hood. You can also directly use `ctest` with more options. For example: 

* **How to configure logging for the tests?**
   Use a file `log.conf` as described in [[Logging-Configuration]].
* **How to get more information on the progress of the tests?**
   Use the option `-V` or even `-VV`, i.e. `ctest -V`. 
* **How to filter test cases?**
   Use the option `-R` for running a specific test or `-E` to exclude a test, i.e. `ctest -R Base`.

## Testing an installation
After installing preCICE, you can test the installed binary and libraries:

```
cd precice/build
make test_install
```

Alternatively, you can find ready-to-use examples in the `examples/` directory. Try building and running these in a local directory to check the preCICE linking.

## Troubleshooting

Are the tests misbehaving? Here are a few hints that may help you understand what is going on.

### All tests fail

Have you built preCICE as a shared library? For example, using `cmake -DBUILD_SHARED_LIBS=ON ..`.

### Getting more output

To enable test output on failure use `export CTEST_OUTPUT_ON_FAILURE=ON`.
To display more information, set the ENV `BOOST_TEST_LOG_LEVEL` to set the boost testing log level, which propagtes down to the preCICE logger. Options are:
```
all|success|test_suite|unit_scope|message|warning|error|cpp_exception|system_error|fatal_error|nothing
```

### If tests (seem to) hang

You can use the `-V` option for verbose output (`ctest -V`). If the tests still seem to hang, remove the folder `precice-run` in `TestOutput/Base/`, where `Base` denotes the testsuite that hangs. Then try `ctest -V` again.

### If tests give warnings 

Don't worry if you see warnings, such as 
```
(0) 19:02:09 [mapping::NearestProjectionMapping]:131 in computeMapping: WARNING: 3D Mesh "InMesh" does not contain triangles. Nearest projection mapping will map to primitives of lower dimension.
``` 
Some tests are supposed to throw warnings. [We are currently working on a mechanism to catch and test those](https://github.com/precice/precice/issues/280).

### Known issues

Since preCICE v2.1.0, `make test` should always work. In older preCICE versions, there are a few cases where the tests are expected to fail. If you still encounter such issues with recent versions of preCICE, please [let us know](https://www.precice.org/resources/#contact).

#### Known MPI Port test failures

There are known errors expected when using OpenMPI (and maybe other MPI implementations, please [let us know](https://www.precice.org/resources/#contact)):

- Variant 1:
   ```
   PACK-PMIX-VALUE: UNSUPPORTED TYPE 0
   PMIX ERROR: ERROR in file src/server/pmix_server.c at line 1956
   ```
- Variant 2:
   ```
   ORTE_ERROR_LOG: Data unpack would read past end of buffer in file dpm_orte.c at line 406
   ```

If you want to ignore this test case so that you can execute the rest of the tests, you can run `ctest -E MPI_Ports` or `make test_base`.

#### Known PETSc RBF test failures 

We have observed [issues](https://github.com/precice/precice/issues/115) with PETSc versions earlier than 3.12. Please upgrade PETSc or ignore these tests using `make test_base`.

#### Known TCP/IP test failures
Tests using TCP/IP sockets sometimes fail if run without network connection. [We are investigating the problem](https://github.com/precice/precice/issues/187). 

