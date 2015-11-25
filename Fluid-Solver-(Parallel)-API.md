**--PAGE UNDER CONSTRUCTION--**

PreCICE offers ease in communication, interpolation and numerical coupling between two separate solver implementations - each with its separate mesh, operations etc. We are taking a look at how PreCICE can be used to couple two parallel solvers. As a user, our first job was to define the configuration file `precice_config_for_1D_solvers_parallel.xml`. We now take a look at the implementations of the two participating solvers, starting with `FluidSolver.cpp`. 

Note, that the purpose of the solvers shown here is to illustrate the positioning and functions of PreCICE commands that are responsible for effective coupling; as a result, the solvers themselves are quite simple, and their parallelization is trivial. Of course, actual programs could be much more complex. 
Okay, let's begin!

