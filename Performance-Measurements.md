Performance measurement of a coupled simulation is a non-trivial task. You have multiple coupled solver, each one running on a separate MPI communicator. That's why, standard tools don't do job here (to our best knowledge) and we develop our own performance tool. 

The projected `EventTimings` is hosted in a [separate repository](https://github.com/precice/EventTimings) and is used within preCICE. Events write performance logging information to files called `precice-MySolver-events.json`. After a simulation, you can use the tool [events2trace](https://github.com/precice/EventTimings/blob/master/docs/events2trace.md) to combine log files from multiple participant to a single global tracing file, which you in turn can visualize with, e.g., the chromium browser tool `chrome://tracing`.

  

