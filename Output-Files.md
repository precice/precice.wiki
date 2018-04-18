During runtime, preCICE writes different output files, which we briefly explain here. If the participant's name is _MySolver_, preCICE will create the following files:
* `iterations-MySolver.txt`: Information per timestep with number of coupling iterations etc.
* `convergence-MySolver.txt`: Information per iteration with current residuals
* `Events-MySolver.log`: Recorded events with timestamps. They can be visualized with scripts found in the [precice/EventTimings repository](https://github.com/precice/EventTimings).
* `EventTimings-MySolver.log`: Time measurements for preCICE routines, collected over multiple runs
* `postProcessingInfo.txt`: Advanced information on the numerical performance of the Quasi-Newton coupling (if used and enabled) 

 