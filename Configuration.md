preCICE needs to be configured at runtime via an `xml` file, typically named `precice-config.xml`. Here, you specify which solvers participate in the coupled simulation, which coupling data values they exchange, which numerical methods are used for data mapping and fixed-point acceleration and many other things. 

On this page, we give a brief introduction to the configuration file. We want to start with an example, the [1D FSI Example](1D-Example) explains its configuration file in [detail](Configuration-File-Serial). Besides this page, there is look-up reference for all valid configuration options. We recommend to only use the reference if you want to look-up a certain option, not as a configuration manual. You can auto-generate the reference like this:
```
./binprecice xml > manual.xml
``` 
A recent copy of the reference can be found [here](XML-Reference).

***







The configuration file, as the name suggests, enables you to alter your program's behavior to a deep level of detail. This guide explains the significance of its content with reference to the serial 1D case [`precice-config.xml`](https://github.com/precice/elastictube1d/blob/master/ConfigurationFiles/precice-config.xml).
You can always generate a complete reference for all allowed options by

where `100` is the desired line length in the output file `manual.xml`. A copy of this can be found in the [XML Reference](https://github.com/precice/precice/wiki/) page.
