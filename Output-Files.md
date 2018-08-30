During runtime, preCICE writes different output files, which we briefly explain here. If the participant's name is _MySolver_, preCICE will create the following files:
* `precice-MySolver-iterations.log`: Information per timestep with number of coupling iterations etc. (only for implicit coupling)
* `precice-MySolver-convergence.log`: Information per iteration with current residuals (only for `second` participant in an implicit coupling)
* `precice-MySolver-events.log`: Recorded events with timestamps. They can be visualized with scripts found in the [precice/EventTimings repository](https://github.com/precice/EventTimings).
* `precice-MySolver-eventTimings.log`: Time measurements for preCICE routines, collected over multiple runs
* `precice-postProcessingInfo.log`: Advanced information on the numerical performance of the Quasi-Newton coupling (if used and enabled) 