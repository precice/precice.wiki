As preCICE is written in C++, using it with your C++ solver is straightforward: Simply use the API in `$PRECICE_ROOT/src/precice/SolverInterface.hpp` and `$PRECICE_ROOT/src/precice/Constants.hpp`. preCICE, however, also offers wrappers around the `C++` API in other languages:
 * **Plain C API**: `$PRECICE_ROOT/src/precice/bindings/c`. For an exemplary usage, you can look at the corresponding [dummy solver](https://github.com/precice/precice/tree/develop/tools/solverdummies/c) or the [CalculiX Adapter](https://github.com/precice/calculix-adapter/blob/master/adapter/PreciceInterface.c).
 * **Older Fortran 77/90/95 API**: `$PRECICE_ROOT/src/precice/bindings/fortran`. For an exemplary usage, you can look at the corresponding [dummy solver](https://github.com/precice/precice/tree/develop/tools/solverdummies/fortran).
 * **Newer Fortran 2003 API**: `$PRECICE_ROOT/src/precice/bindings/f2003`. For an exemplary usage, you can look at the corresponding [dummy solver](https://github.com/precice/precice/tree/develop/tools/solverdummies/f2003).
 * **Python API**: `$PRECICE_ROOT/src/precice/bindings/python`. To built it, have a look at the [instructions](https://github.com/precice/precice/blob/develop/src/precice/bindings/python/README.md). For an exemplary usage, you can look at the corresponding [dummy solver](https://github.com/precice/precice/tree/develop/tools/solverdummies/python) or [the 1D elastic tube example using the Python API](https://github.com/precice/precice/wiki/1D-elastic-tube-using-the-Python-API).
* (coming soon) **MATLAB API**: `$PRECICE_ROOT/src/precice/bindings/matlab`. To build it, have a loot at the [instructions](https://github.com/precice/precice/blob/develop/src/precice/bindings/matlab/README.md). For an exemplary usage, you can look at the corresponding [dummy solver](https://github.com/precice/precice/tree/develop/tools/solverdummies/matlab), if you are using MATLAB > R2018a. Take a look at [this dummy solver](https://github.com/precice/precice/tree/develop/tools/solverdummies/matlab-pre-R2018a), if you use an older MATLAB version.

## Troubleshooting

### python bindings: version of pip3 is too old

If you see the following error
```
error: option --single-version-externally-managed not recognized
```
your version of pip might be too old. Please update pip and try again. One possible way for updating pip is to run the following commands:
```
wget -q https://bootstrap.pypa.io/get-pip.py -O get-pip.py && python3 get-pip.py
```
*Be aware that `python3 get-pip.py` might require root privileges.*

Check your version of pip via `pip3 --version`. For version 8.1.1 and 9.0.1 we know that this problem occurs. *Remark:* you get versions 8.1.1 of pip if you use `sudo apt install python3-pip` on Ubuntu 16.04 (pip version 9.0.1 on Ubuntu 18.04)
<!---
### python bindings: cython is installed via pip, not apt

If you try to install `cython` via `pip3 install --user cython` the following error might occur:

```
Add error msg!!!
```

Try to install `cython` via `sudo apt install cython3` instead.
-->