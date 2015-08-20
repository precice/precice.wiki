PreCICE offers ease in communication between two separate solver implementations - each with its separate mesh, operations etc. As a user, our first job was to define the configuration file `precice_config_for_1D_solvers.xml`. We now take a look at the implementations of the two participating solvers, starting with `fluid_solver.cpp`. 

Note, that the purpose of the solvers shown here is to illustrate the positioning and functions of PreCICE commands that are responsible for effective coupling; as a result, the solvers themselves are quite simple. Of course, actual programs could be much more complex. 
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

After successful compilation, the `fluid_solver` program requires as input 4 inputs:

* Name of the configuration file - this must be the same configuration file that was defined previously.
* The number of mesh elements, which in our example must be equal for both solvers (this is specific to this example only!).
* The dimensionless step-size (see the [problem definition document] (Case_Description)).
* The dimensionless structural stiffness.

This snippet ensures, that the program terminates if the right number of arguments are not provided, else they are read into the respective variables.

***

```cpp
std::string solverName = "FLUID";
SolverInterface interface(solverName, 0, 1);
interface.configure(configFileName);
```

It is important to use the same name for the participant solver as the one used in the configuration file. Using this `solverName`, PreCICE creates a `SolverInterface` instance called `interface`. All PreCICE-related tasks are done through this interface. Since here we use only one process, we assign process ID 0 and only 1 solver process as arguments. With this `interface` object, we configure the participant based on the parameters specified in `configFileName`.

Functions used:

```cpp
SolverInterface (
    const std::string& solverName,
    int                solverProcessIndex,
    int                solverProcessSize);

void configure (
    const std::string& configurationFileName);
```

***

