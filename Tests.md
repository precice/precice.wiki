# Tests
The tests are implemented using the Boost Test unit testing framework.

## Tests for preCICE users
After building preCICE, we strongly suggest that you test it. Fortunately, there is a python 3 script that does this automatically for you!

Prerequisite: The environment variable `PRECICE_ROOT` needs to point to the preCICE root directory. Then run:

```
$PRECICE_ROOT/tools/compileAndTest.py -b
``` 

This executes all the boost tests on 4 MPI ranks. 

**Note:** In the `develop` branch of preCICE, the `-b` option has now been changed to `-t`.

Apart from the screen output, this script will try to create the `$PRECICE_ROOT/tests/` directory with several output files.

## Tests for preCICE developers

If you are a preCICE developer, you may prefer to use the `testprecice` binary directly, with the options you prefer:

`$PRECICE_ROOT/build/last/testprecice -x` runs boost test with colored output.

`$PRECICE_ROOT/build/last/testprecice -x -r detailed -t "*/*PetRadial*"` runs all PetRadial* tests from all test suites using colored output and detailed reporting.


## FAQ
* **How to configure logging for the tests?** Use a file ```log.conf``` as described in [[Logging]].

## Troubleshooting

### Invalid path argument
If you get the following error:
```
Traceback (most recent call last):
File "./compileAndTest.py", line 53, in <module>
os.chdir(args.root)
TypeError: chdir: can't specify None for path argument
```
then most probably the `$PRECICE_ROOT` is not specified correctly. See the instructions above.

### Version-related Python errors
If you get Python errors, make sure that you are using the correct python version. The tests require Python 3. Try running `python3 ./tools/compileAndTest [your arguments]`.