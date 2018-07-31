As preCICE is written in C++, using it with your C++ solver is straight forward: Simply use the API in `$PRECICE_ROOT/src/precice/SolverInterface.hpp` and `$PRECICE_ROOT/src/precice/Constants.hpp`. preCICE, however, also offers wrappers around the `C++` API in other languages:
 * **Plain C API**: `$PRECICE_ROOT/src/precice/adapters/c`. For an exemplary usage, you can look at the corresponding [dummy solver](https://github.com/precice/precice/tree/develop/tools/solverdummies/c) or the [CalculiX Adapter](https://github.com/precice/calculix-adapter/blob/master/adapter/PreciceInterface.c).
 * **Older Fortran 77/90/95 API**: `$PRECICE_ROOT/src/precice/adapters/fortran`. For an exemplary usage, you can look at the corresponding [dummy solver](https://github.com/precice/precice/tree/develop/tools/solverdummies/fortran).
 * **Newer Fortran 2003 API**: `$PRECICE_ROOT/src/precice/adapters/f2003`.
 * **Python API**: `$PRECICE_ROOT/src/precice/adapters/python`. To built it, have a look at the [instructions](https://github.com/precice/precice/tree/develop/src/precice/bindings/python). For an exemplary usage, you can look at the corresponding [dummy solver](https://github.com/precice/precice/tree/develop/tools/solverdummies/python) or [PythonTube](https://github.com/precice/elastictube1d/tree/master/PythonTube).



