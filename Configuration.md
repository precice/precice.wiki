preCICE needs to be configured at runtime via an `xml` file, typically named `precice-config.xml`. Here, you specify which solvers participate in the coupled simulation, which coupling data values they exchange, which numerical methods are used for data mapping and fixed-point acceleration and many other things. 

On this page, we give a brief introduction to the configuration file. We want to start with an example, the [1D FSI Example](1D-Example) explains its configuration file in [detail](Configuration-File-Serial). Besides this page, there is look-up reference for all valid configuration options. We recommend to only use the reference if you want to look-up a certain option, not as a configuration manual. You can auto-generate the reference like this:
```
./binprecice xml > manual.xml
``` 
A recent copy of the reference can be found [here](XML-Reference).

***
The configuration consists, in general, of five parts.
```xml
     <precice-configuration>
        <solver-interface>
           <data .../>
           <mesh .../>
           <participant .../>
           <m2n .../>
           <coupling-scheme .../>
        </solverInterface>
     </precice-configuration>
```

## 1. Coupling data

You need to define which data values the coupled solvers want exchange, e.g. displacements, forces, velocities, or temperature. 
```xml
<data:scalar name="Temperature"/>
<data:vector name="Forces"/>
```
Once you have defined these fields, you can use the preCICE API to access them: 
```c++
int temperatureID = precice.getDataID("Temperature", meshID);
``` 