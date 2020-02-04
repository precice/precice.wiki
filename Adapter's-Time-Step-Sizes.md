The [adapter example](Adapter-Example) gives an overview on how to write a preCICE adapter. On this page, we have a closer look on how different timestep sizes are managed. 

In principle your adapter should do the following: 
```cpp
...
double dt; // solver timestep size
double precice_dt; // maximum precice timestep size

precice_dt = precice.initialize();
while (not simulationDone()){ // time loop
	dt = beginTimeStep(); // e.g. compute adaptive dt 
	dt = min(precice_dt, dt);
	computeTimeStep(dt); // solve single physics equations
	precice_dt = precice.advance(dt);
	endTimeStep(); // e.g. update variables, increment time
}
```
In the [coupling scheme configuration](Coupling-Scheme-Configuration), you can choose whether a serial or parallel coupling is applied. For this, you do not have to alter the above code. Furthermore, you can choose among two options how time window (= coupling time step) sizes are treated:

```xml
<time-window-size value="..." method="..."/>
```    
For serial coupling `method` can be either `"fixed"` or `"first-participant"`. For parallel coupling, only `"fixed"` is possible, which is also always the default. Again, to switch between variants, you do not have to alter the above adapter code. 

***

# Fixed Time-Stepping

For this variant, you define a fixed window timestep size in the preCICE configuration (`value`). Both coupled participants can use smaller timestep sizes, but then they subcycle, i.e. coupling data is only exchanged at the end of each window. The figure below illustrates this procedure (k is the subcycling index, the dashed lines mark the window): 
* After each (sub) timestep, each participant tells preCICE which timestep size `dt` it just used. This way, preCICE can keep track of the total time and returns the remainder time to the next window `dt_precice`. Be aware that only the timestep size and no coupling data is exchanged for substeps; coupling data is only exchanged at the end of the window (dashed line).
* The participant computes its next (adaptive) timestep size. This can now be larger or smaller than the remainder. 
  * If it is larger, the remainder `dt_precice` is used instead (orange participant below, dark orange is used).
  * If it is smaller, the participant's timestep size `dt` can be used (blue participant below, dark blue is used).
  * These two cases are reflected in the formula `dt = min(precice_dt, dt)`. 

[[images/parallel-time-stepping.png]]

This procedure is independent of whether a serial or a parallel coupling scheme is used.
For parallel coupling, both solvers run together and everything happens simultaneously in both participants, while for serial coupling, the first participant needs reach the end of the window before the second one can start.

***

# First Participant Time-Stepping

Now, the `first` participant sets the timestep size. Of course, this requires that the `second` participant runs after the `first`. Thus, the option is only supported for serial coupling. Also, obviously, in the configuration, no window size `value` needs to be configured. The figure below illustrates the procedure.
* The blue participant B is `first` and computes a step with its timestep size
* In `advance`, this timestep size is given to preCICE.
* preCICE has tracked the time level of the orange participant A and returns the remainder to reach B's timestep size.
* A computes its next (adaptive) timestep size. This can now be larger or smaller than the remainder. 
  * If it is larger, the remainder `dt_precice` is used instead (the case below, dark orange is used).
  * If it is smaller, the participant's timestep size `dt` can be used (not visualized).
  * These two cases are again reflected in the formula `dt = min(precice_dt, dt)`. 
* The procedure starts over: The blue participant B starts again. Please note: `precice_dt` on the blue side is always infinity such that `min(dt,precice_dt)==dt`.  

[[images/serial-time-stepping.png]]

Important to note again is that the adapter code does not need to be altered independent of whether the participant is `first` or `second`, whether a serial or a parallel coupling is used, or whether the time-stepping method is `fixed` or `first-participant`. Everything can be configured at run time. Even if  [implicit coupling](Adapter-Example#implicit-coupling) is used. 
