**experimental!** As this feature is under development, we do not recommend building preCICE using cmake yet. Please refer to [our buildings instructions](https://github.com/precice/precice/wiki/Building), if you want to be on the safe side.

# Using cmake

1. go to `PRECICE_ROOT`
2. create a `build` directory: `$mkdir build`
3. enter the `build` directory: `$cd build`
4. from inside the `build` directory run `cmake ..`
5. run `make`, add `-j4` if you want
6. create a symbolic link that links `build` to `build/last`, by executing `$ln -s . last`. (workaround for [#217](https://github.com/precice/precice/issues/217))
7. test your build by running `python3 tools/compileAndTest.py -t --run_test="\!@MPI_Ports" --run_test="\!MappingTests/PetRadialBasisFunctionMapping/Parallel/*"` (see [Troubleshooting](https://github.com/precice/precice/wiki/Tests#troubleshooting) for reasons, why certain tests are excluded)

**comment** If you do not want to create the symbolic link (step 6), you can also use the option `-b build` for changing the build folder that is used by `compileAndTest.py`.

