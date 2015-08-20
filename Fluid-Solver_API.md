preCICE offers ease in communication between two separate solver implementations | each with its separate mesh, operations etc. As a user, our first job was to define the configuration file `precice_config_for_1D_solvers.xml`. We now take a look at the implementations of the two participating solvers, starting with `fluid_solver.cpp`. 

Note, that the purpose of the solvers shown here is to illustrate the positioning and functions of preCICE commands that are responsible for effective coupling; as a result, the solvers themselves are quite simple. Of course, actual programs could be much more complex. 
Okay, lets begin!

***

```cpp
if (argc != 5)
{
    cout << endl;
    cout << "Usage: " << argv[0] <<  " configurationFileName N tau kappa" << endl;
    cout << "N:     Number of mesh elements, needs to be equal for fluid and structure solver." << endl;
    cout << "tau:   Dimensionless time step size." << endl;
    cout << "kappa: Dimensionless structural stiffness." << endl;
    return -1;
}

std::string configFileName(argv[1]);
int N        = atoi(argv[2]);
double tau   = atof(argv[3]);
double kappa = atof(argv[4]);
```

After successful compilation, the fluid_solver program requires as input 4 inputs:

* Name of the configuration file - this must be the same configuration file that was defined previously.
* The number of mesh elements, which in our example must be equal for both solvers (this is specific to this example only!).
* The dimensionless step-size (see the problem definition document).
* The dimensionless structural stiffness.

This snippet ensures, that the program terminates if the right number of arguments are not provided, else they are read into the respective variables.