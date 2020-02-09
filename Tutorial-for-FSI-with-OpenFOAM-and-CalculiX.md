_This is a new tutorial, please [give us your feedback!](https://www.precice.org/resources/#contact)_

This tutorial describes how to run a fluid-structure interaction simulation with OpenFOAM and CalculiX. The files for this tutorial can be found in the [tutorials repository](https://github.com/precice/tutorials/tree/master/FSI/) and are prepared for OpenFOAM v1812 and CalculiX 2.13. Newer versions should work, as well. See also our [notes on compatibility with OpenFOAM versions.](https://github.com/precice/openfoam-adapter/wiki/Notes-on-OpenFOAM)

You may also find [more tutorials on the preCICE wiki](https://github.com/precice/precice/wiki). In particular, see the previous tutorials "[FSI with SU2 and CalculiX](https://github.com/precice/precice/wiki/FSI-tutorial)" and "[CHT with OpenFOAM: Flow over a heated plate](https://github.com/precice/openfoam-adapter/wiki/Tutorial-for-CHT:-Flow-over-a-heated-plate)". They describe the configuration of preCICE and of the OpenFOAM adapter in more details.

## Case setup

Three cases are discussed here. In the first case, an elastic flap is attached perpendicularly to the flow. In the second case, the fluid flows around a cylinder and a horizontal flap downstream, making the flap oscillate. In the third case, the fluid flows through a tube that expands due to the fluid pressure.  

### Perpendicular flap

The geometry of this case is similar to the one described in the tutorial "[FSI with SU2 and CalculiX](https://github.com/precice/precice/wiki/FSI-tutorial)". An elastic flap is located at the bottom-center of a channel and it gets deformed by the flow.

[[images/FSI_OF_CCX/flap_perp.png]]

The inflow velocity is 10 m/s (uniform) on the left boundary.
At the outlet, pressure is set to zero and velocity to `zeroGradient`.
The top, bottom and flap are walls with the `noslip` condition. 
This is a quasi-2D simulation, with one cell in width and empty conditions are imposed on the front and back.

On the structural side, the flap is clamped at the bottom. For all points, movement in z-direction and rotation about the x- and y-axis is prohibited.

### Cylinder with a flap

The setup for this tutorial is based on the the cylinder with a flap benchmarking case from Turek and Hron [1].

[[images/FSI_OF_CCX/cylinderFlap.png]]

The flow in the domain is determined by a fixedValue velocity at the inlet (uniform). In the time interval [0-2] seconds, the inlet velocity is linearly increased from 0 to 2 m/s, leading to a Reynolds number of 200, where the diameter of the cylinder is used as the characteristic length scale.

Note that **the inflow condition is not parabolic**, in contrast to what specified at the original benchmarking case [1]. A parabolic inflow is easy to recreate, using for example the third-party package [swak4foam](https://openfoamwiki.net/index.php/Contrib/swak4Foam) that adds the [groovyBC](https://openfoamwiki.net/index.php/Contrib/groovyBC) boundary condition. These packages are **not** required for this tutorial.

### Expanding tube

The expanding tube test case involves a cylinder fluid domain surrounded by a solid domain. A pressure inlet boundary condition is applied at the inlet for 3 milliseconds, and then 0 set to zero for a further 7 millisecond. The pressure of the fluid expands the tube which then relaxes once the pressure decreases.

The expanding tube test case comes with the interface surface mesh connectivity of the solid domain. This allows the use of nearest-projection mapping of the displacements of the solid domain. In order to run the example with nearest projection mapping, the "node-mesh-with-connectivity" must be specified in the config.yml file. The steps to perform [nearest-projection mapping](https://github.com/precice/calculix-adapter) are provided in the CalculiX adapter.

## Used solvers

Fluid flow: **OpenFOAM**, solver pimpleFoam (pimpleDyMFoam in older versions). This is a free transient solver for incompressible, turbulent flow of Newtonian fluids on a moving mesh. See the OpenFOAM website for more: [ESI Group variant](https://www.openfoam.com/), [The OpenFOAM Foundation variant](https://openfoam.org/). See also our [notes on compatibility with OpenFOAM versions.](https://github.com/precice/openfoam-adapter/wiki/Notes-on-OpenFOAM)

Structure deformation: **CalculiX**, a free three-dimensional finite element solver for structural deformation. See the [CalculiX website](http://www.calculix.de/) for more.

## Step 1: Install required software

For simulating the described case, the following software is necessary:

* [OpenFOAM](https://www.openfoam.com/releases/openfoam-v1806/): the package that provides the fluid solver. Using OpenFOAM under Docker is **not** recommended in this case, because you would need to build CalculiX and preCICE inside the same container. So better build OpenFOAM on your Linux machine or look for packages for your distribution. See also our [notes on OpenFOAM](https://github.com/precice/openfoam-adapter/wiki/Notes-on-OpenFOAM).

* [CalculiX](http://www.dhondt.de/cgx_2.13.all.tar.bz2): the package that provides the solid solver. See our [building instructions for CalculiX](https://github.com/precice/calculix-adapter/wiki/Installation-instructions-for-CalculiX) or the [official building instructions](http://www.dhondt.de/cgx_2.13.INSTALL). You also need CGX to be installed and executable as `cgx` (for example, on Ubuntu, installing the `calculix-cgx` package). If you have it installed as e.g. `cgx_2.13`, adjust the run scripts or create an alias/link to it.

* [preCICE](https://github.com/precice/precice/wiki/Building): the coupling library. **Important:** Build it with PETSc enabled! (PETSc-enabled RBF mapping) In case you have problems running this tutorial, check if [this PETSc-related known problem](https://github.com/precice/precice/wiki/Tests#known-petsc-rbf-test-failures) applies to you (e.g. try running with nearest-neighbor mapping instead of RBF).

After installing both solvers and preCICE, you need to [build the OpenFOAM adapter](https://github.com/precice/openfoam-adapter/wiki/Building) and the [CalculiX adapter for version 2.13](https://github.com/precice/calculix-adapter/). We have also collected some [installation instructions for CalculiX](https://github.com/precice/calculix-adapter/wiki/Installation-instructions-for-CalculiX).

## Step 2: Setup solvers

Both cases are already configured. If you want to learn more about the configuration, you may read the following pages:

* [Fluid simulation with OpenFOAM](https://github.com/precice/openfoam-adapter/wiki/OpenFOAM-setup-(fluid)):
   This page is part of the [CHT tutorial with OpenFOAM: Flow over a heated plate](https://github.com/precice/openfoam-adapter/wiki/Tutorial-for-CHT:-Flow-over-a-heated-plate). While this describes the setup for a CHT simulation, the biggest part of it also applies here. See the [OpenFOAM adapter configuration page](https://github.com/precice/openfoam-adapter/wiki/Configuration) for more.
* [FEM simulation with CalculiX](https://github.com/precice/precice/wiki/CalculiX_setup):
   This page is part of the [FSI tutorial with SU2 and CalculiX](https://github.com/precice/precice/wiki/FSI-tutorial).

Compared to the SU2-CalculiX tutorial, in this case we use two interface meshes on the `Fluid` participant. In particular, we use the centers-based mesh `Fluid-Mesh-Faces`, over which OpenFOAM writes forces, and the nodes-based mesh `Fluid-Mesh-Nodes`, over which it reads displacements.

This is defined in the OpenFOAM adapter's configuration file `Fluid/system/preciceDict` as:

```c++
interfaces
{
  Interface1
  {
    mesh              Fluid-Mesh-Faces;
    patches           (flap);
    locations         faceCenters;
    
    readData
    (
    );
    
    writeData
    (
      Forces0
    );
  };
  
  Interface2
  {
    mesh              Fluid-Mesh-Nodes;
    patches           (flap);
    locations         faceNodes;
    
    readData
    (
      Displacements0
    );
    
    writeData
    (
    );
  };
};
```

In the preCICE configuration file (`precice-config.xml`), each of the fluid meshes uses only one of the defined data objects, while the solid mesh uses both:

```xml
<mesh name="Fluid-Mesh-Faces">
    <use-data name="Forces0"/>
</mesh>

<mesh name="Fluid-Mesh-Nodes">
    <use-data name="Displacements0"/>
</mesh>

<mesh name="Solid">
    <use-data name="Forces0"/>
    <use-data name="Displacements0"/>
</mesh>
```

Similarly, we can use all the defined meshes in the `Fluid` participant, write and read data from the respective meshes and do the mappings there (in this case, [RBF mapping](https://github.com/precice/precice/wiki/Mapping-Configuration), which requires preCICE to be [built with PETSc enabled](https://github.com/precice/precice/wiki/Building)). You may change these tags to `mapping:nearest-neighbor` if you don't have PETSc installed.

```xml
<write-data name="Forces0" mesh="Fluid-Mesh-Faces"/>
<read-data name="Displacements0" mesh="Fluid-Mesh-Nodes"/>
<mapping:petrbf-thin-plate-splines direction="write" from="Fluid-Mesh-Faces" to="Solid" constraint="conservative" y-dead="true" />
<mapping:petrbf-thin-plate-splines direction="read" from="Solid" to="Fluid-Mesh-Nodes" constraint="consistent"/>
```

Concerning the coupling scheme, the perpendicular flap case is configured for explicit coupling by default, as it is meant to be a quick simulation through which you can learn using preCICE. The implicit coupling configuration is also available as a commented-out snippet in the same file. For the cylinder-flap case, however, we have to use implicit coupling due to instabilities that an explicit scheme would cause.

## Step 3: Simulate

In order to run the coupled simulation, you can simply use the scripts `./Allrun` for a serial run, or `./Allrun_parallel` for a parallel run. The output of each step will be redirected to log files. The perpendicular flap case will simulate 5s in approximately one minute. The cylinder-flap case, on the other hand, will take several hours to simulate 10s. You can properly kill the simulation earlier by pressing `c`.

You can cleanup the simulation using `Allclean`.

The parallel version differs in the following way:
* It decomposes the OpenFOAM cases before the run and reconstructs them after it
* It runs the OpenFOAM solvers with MPI (and the `-parallel` flag).
* It reconstructs the OpenFOAM case at the end.

Note that CGX is used to prepare the Solid participant and it should be executable by running `cgx`. If it has a different name (e.g. `cgx_2.13`), adapt the respective run script, or set an alias/link from `cgx` to `cgx_2.13`.

**Important:** Note also that, if you use an OpenFOAM version older than v1806 or 6, you need to change the solver from `pimpleFoam` to `pimpleDyMFoam` in the file `Fluid/system/controlDict`.

In both scenarios, try experimenting with the inlet velocity (file `Fluid/0.orig/U`, patch `inlet`), or the with fluid density and viscosity (file `Fluid/constant/transportProperties`, parameters `rho` and `nu`). You may also experiment with the Young's modulus and the material density (file `Solid/add_material.inp`/`Solid/flap.inp`, entries `ELASTIC` and `DENSITY`).

## Step 4: Visualize

After the first results are written (a new time directory will be created), you may visualize the results and get pictures similar to the ones shown at the case description above.

### OpenFOAM results

For the OpenFOAM results, you can use ParaView and open the allready-provided `Fluid.foam` file (intentionally empty). If you installed ParaView as part of the OpenFOAM installation, you can use `paraFoam -case Inner-Fluid` instead. This will trigger a different reader, which is provided for your specific OpenFOAM version.

In case you run the fluid case in parallel, you need to reconstruct it before being able to visualize it in ParaView. This can be done with the command `reconstructPar`, which is automatically executed at the end of the `Allrun_parallel`, if the simulation completed successfully.

Note that there is an [open issue](https://github.com/precice/openfoam-adapter/issues/26) that leads to additional "empty" result directories when running with some OpenFOAM versions under implicit coupling, leading to inconveniences during post-processing. Please run the script `removeObsoleteSolvers.sh` to delete the additional files.

### CalculiX results

Unfortunately, ParaView does not support CalculiX result files. You may see the results in CGX or convert them using 3rd-party tools.

You may run CGX as `cgx -v Solid/flap.frd`. We also provide a script as a shortcut to the CGX commands required for showing a simple animation. Execute it with `cgx -b Solid/post_flap.fbd`.

### preCICE watchpoint

In the `precice-config.xml` we specified a [watchpoint](https://github.com/precice/precice/wiki/Watchpoint-Configuration) on the tip of the flap (in both cases):

```xml
<watch-point mesh="Solid" name="point1" coordinate="0.6; 0.2; 0." />
```

The coordinates here correspond to the `cylinderFlap` case. 

You can plot the position of this point over time using the script `plotDisplacement.sh`, which executes `gnuplot` with a set of predefined options. For the `cylinderFlap` case, you should then get the following graph, which shows that the tip of the flap oscillates with a constant frequency, after some start-up time.

[[images/FSI_OF_CCX/plotDisplacementCylinderFlap.png]]

## Disclaimer

This offering is not approved or endorsed by OpenCFD Limited, producer and distributor of the OpenFOAM software via www.openfoam.com, and owner of the OPENFOAM® and OpenCFD® trade marks.

## References

[1]  S. Turek, J. Hron, M. Madlik, M. Razzaq, H. Wobker, and J. Acker. Numerical simulation and benchmarking of a monolithic multigrid solver for fluid-structure interaction problems with application to hemodynamics. In H.-J. Bungartz, M. Mehl, and M. Schäfer, editors, Fluid Structure Interaction II: Modelling, Simulation, Optimization, page 432. Springer Berlin Heidelberg, 2010.
