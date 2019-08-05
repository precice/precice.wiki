During runtime, preCICE writes different output files, which we briefly explain here. If the participant's name is _MySolver_, preCICE will create the following files:
* `precice-MySolver-iterations.log`: Information per timestep with number of coupling iterations etc. (only for implicit coupling)
* `precice-MySolver-convergence.log`: Information per iteration with current residuals (only for `second` participant in an implicit coupling)
* `precice-MySolver-events.json`: Recorded events with timestamps. See page on [performance measurements](Performance-Measurements).

* `precice-postProcessingInfo.log`: Advanced information on the numerical performance of the Quasi-Newton coupling (if used and enabled) 

In preCICE [v1.3.0](https://github.com/precice/precice/releases/tag/v1.2.0) and earlier, instead of `precice-MySolver-events.json` two performance output files were used: `precice-MySolver-events.log` and `precice-MySolver-eventTimings.log`.

In preCICE [v1.2.0](https://github.com/precice/precice/releases/tag/v1.2.0) and earlier, slightly different names were used: `iterations-MySolver.txt`,`convergence-MySolver.txt`, `Events-MySolver.log`,`EventTimings-MySolver.log`, and `postProcessingInfo.txt`.