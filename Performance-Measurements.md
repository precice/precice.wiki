Performance measurement of a coupled simulation is a non-trivial task. You have multiple coupled solver, each one running on a separate MPI communicator. That's why, standard tools don't work here (to our best knowledge) and we develop our own performance tool. 

The project `EventTimings` is hosted in a [separate repository](https://github.com/precice/EventTimings) and is used within preCICE. Events write performance logging information to files called `precice-MySolver-events.json`. After a simulation, you can use the tool [events2trace](https://github.com/precice/EventTimings/blob/master/docs/events2trace.md) to combine log files from multiple participants to a single global tracing file, which you can then visualize with, e.g., the chromium browser tool `chrome://tracing`.

You can also find an overview of the event timings in the file `precice-MySolver-events-summary.log`.

  

