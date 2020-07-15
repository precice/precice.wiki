All the cases of the [CHT Tutorial with OpenFOAM and CalculiX](Tutorial-for-CHT-with-OpenFOAM-and-CalculiX) are already set up. However, if you want to know some important details about them, keep reading.

## Inner and Outer Fluid (OpenFOAM)

For both the Inner Fluid and the Outer Fluid we are using the buoyantSimpleFoam solver. This is the steady-state equivalent of the solver used in the [Tutorial for CHT: Flow over a heated plate](Tutorial-for-CHT:-Flow-over-a-heated-plate) and [the configuration is similar](https://github.com/precice/openfoam-adapter/wiki/OpenFOAM-setup-(fluid)). We present here the configuration for the Inner-Fluid; almost the same configuration applies for the Outer-Fluid.

### Mesh

The mesh is already prepared with [SimScale](https://www.simscale.com/). We plan to extend the tutorial also to the mesh creation soon.

### Boundary conditions

The different in this case, compared to the [Heated Plate scenario](Tutorial-for-CHT:-Flow-over-a-heated-plate) is that instead of exchanging Temperature and Heat Flux, the participants exchange Sink Temperature and Heat Transfer Coefficient. This is a [Robin boundary condition](https://en.wikipedia.org/wiki/Robin_boundary_condition) and we need to specify a `mixed` boundary condition for the interface in the `0/T` file:

```c++
dimensions      [0 0 0 1 0 0 0];

internalField   uniform 283;

boundaryField
{
    outlet
    {
        type            zeroGradient;
    }
    inlet
    {
        type            fixedValue;
        value           uniform 283;
    }
    interface
    {
        type            mixed;
        refValue	uniform 293;
        valueFraction	uniform 0.5;
        refGradient	uniform 0;
    }
    adiabatic
    {
        type            zeroGradient;
    }
}
```

Refer to the [OpenFOAM User Guide](https://www.openfoam.com/documentation/user-guide/boundaries.php) for more information. The boundary values will be overwritten by preCICE.

### Model properties

Similarly to the [Flow over a heated plate](https://github.com/precice/openfoam-adapter/wiki/OpenFOAM-setup-(fluid)), the viscosity and the Prandtl number need to be defined in the `constant/thermophysicalProperties` file.

### Control of the simulation

This tutorial is expected to take approximately one hour to complete 500 iterations. You can adjust the end time in the `precice-config_serial.xml` file (or the parallel equivalent), since preCICE controls the end of the simulation.

Notice that in the `system/controlDict` file the following lines are added, in order to load the adapter:

```c++
functions
{
    preCICE_Adapter
    {
        type preciceAdapterFunctionObject;
        libs ("libpreciceAdapterFunctionObject.so");
    }
}
```

### The OpenFOAM adapter's configuration file

Each OpenFOAM case needs to have its own adapter configuration file in its case directory, `system/preciceDict`. In this case, it contains the following:

```c++
preciceConfig "precice-config.xml";

participant Inner-Fluid;

modules (CHT);

interfaces
{
  Interface1
  {
    mesh              Inner-Fluid-to-Solid;
    patches           (interface);
    
    readData
    (
      Sink-Temperature-Solid
      Heat-Transfer-Coefficient-Solid
    );
    
    writeData
    (
      Sink-Temperature-Inner-Fluid
      Heat-Transfer-Coefficient-Inner-Fluid
    );
  };
};
```

Notice the following:
* The `patches` list contains the patch `interface`, which was also used in the `0/T` file.
* The `read-data` and `write-data` contain two entries, as both the Sink Temperature and the Heat Transfer Coefficient are needed for both the participants.
* We define a different set of coupled variables for the two participants (`*-Solid` and `*-Inner-Fluid`). Read more in the [OpenFOAM adapter configuration page](https://github.com/precice/openfoam-adapter/wiki/Configuration).
* All the information (apart from the `patches`) needs to be in accordance to the `precice-config.xml`.

## Solid (CalculiX)

### Solver configuration

The Solid case contains the following files:
* `solid.inp`: The main case configuration file. Through this, several other files are included.
* `all.msh`: The mesh file.
* `inner-interface.flm`, `outer-interface.flm`: Films
* `inner-interface.nam`, `outer-interface.nam`: Names
* `inner-interface.sur`, `outer-interface.sur`: Surfaces
* `adiabatic.dfl`: DFlux
(better descriptions will be added soon)

### The CalculiX adapter's configuration file

The CalculiX adapter expects a configuration file `config.yml` to be present in the same directory with the `precice-config.xml`. In it, it expects to find an entry with its participant name. Apart from this, this file has the same structure with the one for the OpenFOAM adapter:

```yml
participants:
  Solid:
    interfaces:
    - mesh: Solid-to-Inner-Fluid
      patch: inner-interface
      read-data: [Sink-Temperature-Inner-Fluid, Heat-Transfer-Coefficient-Inner-Fluid]
      write-data: [Sink-Temperature-Solid, Heat-Transfer-Coefficient-Solid]
    - mesh: Solid-to-Outer-Fluid
      patch: outer-interface
      read-data: [Sink-Temperature-Outer-Fluid, Heat-Transfer-Coefficient-Outer-Fluid]
      write-data: [Sink-Temperature-Solid, Heat-Transfer-Coefficient-Solid]
precice-config-file: precice-config.xml
```

Notice that:
* The Solid participant *reads* what the Inner-Fluid and the Outer-Fluid participants *write*. 
* The Solid participant needs configuration for both meshes (interfaces). If the syntax confuses you, have a look at the [YAML page on Wikipedia](https://en.wikipedia.org/wiki/YAML).
