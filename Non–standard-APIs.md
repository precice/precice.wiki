As preCICE is written in C++, using it with your C++ solver is straightforward: Simply use the API in `$PRECICE_ROOT/src/precice/SolverInterface.hpp` and `$PRECICE_ROOT/src/precice/Constants.hpp`. preCICE, however, also offers wrappers around the `C++` API in other languages:
 * **Plain C API**: `$PRECICE_ROOT/src/precice/bindings/c`. For an exemplary usage, you can look at the corresponding [dummy solver](https://github.com/precice/precice/tree/develop/tools/solverdummies/c) or the [CalculiX Adapter](https://github.com/precice/calculix-adapter/blob/master/adapter/PreciceInterface.c).
 * **Older Fortran 77/90/95 API**: `$PRECICE_ROOT/src/precice/bindings/fortran`. For an exemplary usage, you can look at the corresponding [dummy solver](https://github.com/precice/precice/tree/develop/tools/solverdummies/fortran).
 * **Newer Fortran 2003 API**: `$PRECICE_ROOT/src/precice/bindings/f2003`. For an exemplary usage, you can look at the corresponding [dummy solver](https://github.com/precice/precice/tree/develop/tools/solverdummies/f2003).
 * **Python API**: `$PRECICE_ROOT/src/precice/bindings/python`. To built it, have a look at the [instructions](https://github.com/precice/precice/blob/develop/src/precice/bindings/python/README.md). For an exemplary usage, you can look at the corresponding [dummy solver](https://github.com/precice/precice/tree/develop/tools/solverdummies/python) or [the 1D elastic tube example using the Python API](https://github.com/precice/precice/wiki/1D-elastic-tube-using-the-Python-API).



