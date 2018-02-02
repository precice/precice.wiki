All the cases of the [CHT Tutorial with OpenFOAM and CalculiX](Tutorial-for-CHT-with-OpenFOAM-and-CalculiX) are already set up. However, if you want to know some important details about them, keep reading.

## Inner Fluid (OpenFOAM)

For both the Inner Fluid and the Outer Fluid we are using the buoyantSimpleFoam solver. This is the steady-state equivalent of the solver used in the [Tutorial for CHT: Flow over a heated plate](Tutorial-for-CHT:-Flow-over-a-heated-plate) and [the configuration is similar](https://github.com/precice/openfoam-adapter/wiki/OpenFOAM-setup-(fluid)).

### Mesh

The mesh is already prepared by [SimScale](https://www.simscale.com/). We plan to extend the tutorial also to the mesh creation.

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

Refer to the [OpenFOAM User Guide](https://cfd.direct/openfoam/user-guide/boundaries/) for more information. The boundary values will be overwritten by preCICE.

### Model properties

Similarly to the [Flow over a heated plate](https://github.com/precice/openfoam-adapter/wiki/OpenFOAM-setup-(fluid)), the viscosity and the Prandtl number need to be defined in the `constant/thermophysicalProperties` file.

### Control of the simulation

This tutorial is expected to take approximately one hour to complete 500 iterations. You can adjust the end time in the `precice-config_serial.xml` file (or the parallel equivalent), as preCICE controls the end of the simulation.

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

Each OpenFOAM case needs to have its own adapter configuration file in its case directory, named `precice-adapter-config.xml`. In this case, it contains the following:

```yml
participant: Inner-Fluid

precice-config-file: precice-config.xml

interfaces:
    - mesh: Inner-Fluid-to-Solid
      patches: [interface]
      read-data: [Sink-Temperature-Solid, Heat-Transfer-Coefficient-Solid]
      write-data: [Sink-Temperature-Inner-Fluid, Heat-Transfer-Coefficient-Inner-Fluid]
```

Notice the following:
* The `patches` list contains the patch `interface`, which was also used in the `0/T` file.
* The `read-data` and `write-data` contain two entries, as both the Sink Temperature and the Heat Transfer Coefficient are needed for both the participants.
* We define a different set of coupled variables for the two participants (`*-Solid` and `*-Inner-Fluid`). Read more in the [OpenFOAM adapter configuration page](https://github.com/precice/openfoam-adapter/wiki/Configuration).
* All the information (apart from the `patches`) needs to be in accordance to the `precice-config.xml`.