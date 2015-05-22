### Building preCICE

1. Go to a directory where you want to have the preCICE repository files in a subfolder, e.g., your eclipse workspace.
2. Clone the project repository, e.g., by tpying ```git clone http://vmbungartz6.informatik.tu-muenchen.de/gatzhamm/precice.git```.
3. Get Boost (recommended is 1.53.0, you don't need to compile/install it, also compare [Compiler Compatiblity Matrix] (CompilerCompatiblityMatrix)) from www.boost.org.
4. Get Python (2.x) with NumPy from http://www.python.org/ and http://www.numpy.org/ or install it using your package manager.
5. Get SCons from http://www.scons.org/ or install it using your package manager.
6. Go into the cloned repository and type ```scons```, this will start a first attempt to build which will probably fail.
7. Check whether the displayed build options and environment variables are suitable for your installation. Adapt them as needed, see also the next section.
8. Again, call ```scons``` with desired options and exported environment variables.
9. When the build finishes without errors, an executable ```binprecice```, and a library ```libprecice.a``` are available in the build folder.

### Configuring the environment variables

In build step 8 the environment variables should be adapted if needed. Here is a short guide on that: 
* ```PRECICE_BOOST_ROOT``` should contain the path to the folder containing the folder ```boost``` with all headers.
* The other variables are include and library search pathes, as well as library names (without the initial lib and the suffix .a or .so)

### Building dependency: Petsc
1. Get version 3.5 from http://www.mcs.anl.gov/petsc/download/index.html or using ```git clone -b maint https://bitbucket.org/petsc/petsc petsc```
2. Change into that directory and compile with or without debugging: ```./configure --with-debugging=0``` (disable debugging for optimal performance)
3. Use the make command like the configure script proposes, e.g.
```make PETSC_DIR=/data2/scratch/lindner/petsc PETSC_ARCH=arch-linux2-c-opt all```
Further documentation see: http://www.mcs.anl.gov/petsc/documentation/installation.html
4. Usage: You will need to add petsc to your dynamic linker search path:
```export LD_LIBRARY_PATH=$PETSC_DIR/$PETSC_ARCH/lib```

If you do not want to use petsc, use ```petsc=off``` as argument to scons when compiling precice.
