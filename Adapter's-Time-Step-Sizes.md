preCICE provides two time-stepping methods that can be chosen by the user according to their problem type:
* fixed time-stepping
* first participant time-stepping

In the first method, coupling times are imposed by preCICE.This method can be used for both serial and parallel runs. As it can be seen in the following picture, at the beginning of each time step solver has two options for the sub-step. The first one is produced by solver itself and the second one is provided by preCICE, which is the difference between current time and next coupling time. Solver always has to choose the smaller option. In the picture, dark blue and orange arrows show the chosen time step and light ones are ignored since they are larger. After selecting the right time step, solver needs to report it to the preCICE so it can calculate the current time. This method can be used by choosing the "FIXED_DT" as the time stepping method in the configuration file. In parallel computations, both solvers run together and this process happens simultaneously at both solvers, while in the serial computations one solver needs to wait until the other one reaches the next coupling time.

[[images/parallel-time-stepping.png]]
