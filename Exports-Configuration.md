By defining an export, you can write coupling data to vtk files.

```xml
<participant name="MySolver1"> 
    <use-mesh name="MyMesh1" provide="yes"/>
    ...
    <export:vtk directory="preCICE-output" />
    ...
</participant>
```
With `directory`, you can give an extra folder to write the vtk files to, relative to the location from where you start the participant. preCICE writes output for every `use-mesh` separately. 

Of course, this is only the data at the coupling surface. So the main purpose of this feature is to debug, not to analyze physical results. 

If you have not defined edges or triangles, the vtk files will only contain point data. Be sure to visualize them correctly in you favorite visualization program, e.g. via glyphs in Paraview. 

Optional parameters:
* `timestep-interval="{integer}"` if you only want output every x timesteps
* `every-iteration="true"` if want output for every coupling iteration (for an implicit coupling scheme)

# Visualization with Paraview
* Use a `Delaunay 2D` filter to get a surface from the points. If your coupling surface is not XY-aligned, use the `best fitting plane` setting of the filter.
