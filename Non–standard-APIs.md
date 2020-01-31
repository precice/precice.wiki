As preCICE is written in C++, using it with your C++ solver is straightforward: Simply use the API in `$PRECICE_ROOT/src/precice/SolverInterface.hpp`. preCICE, however, also offers wrappers around the `C++` API in other languages:
 * **C API**: `$PRECICE_ROOT/extras/bindings/c`. Have a look at the corresponding [dummy solver](https://github.com/precice/precice/tree/develop/examples/solverdummies/c) or the [CalculiX Adapter](https://github.com/precice/calculix-adapter/blob/master/adapter/PreciceInterface.c) for an example.
 * **Fortran 77/90/95 API**: `$PRECICE_ROOT/extras/bindings/fortran`. Have a look at the corresponding [dummy solver](https://github.com/precice/precice/tree/develop/examples/solverdummies/fortran) for an example.
 * **Fortran 2003 API / Fortran module**: see the [fortran-module repository](https://github.com/precice/fortran-module). Have a look at the corresponding [dummy solver](https://github.com/precice/fortran-module/tree/master/examples/solverdummy) for an example.
 * [**Python API**](https://github.com/precice/python-bindings): Have a look at the corresponding [dummy solver](https://github.com/precice/precice/tree/develop/tools/solverdummies) or [the 1D elastic tube example using the Python API](https://github.com/precice/precice/wiki/1D-elastic-tube-using-the-Python-API) for an example.
* (coming soon) [**MATLAB API**](https://github.com/precice/matlab-bindings): To build it, have a look at the [instructions](https://github.com/precice/matlab-bindings/blob/develop/README.md). Have a look at the corresponding [dummy solver](https://github.com/precice/precice/tree/develop/tools/solverdummies/matlab) for an example.

All the language bindings are calling the C++ API of preCICE and some of them are interdependent. Here is an overview of what uses what:

![Overview of the preCICE language bindings](images/Bindings/Bindings.png)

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