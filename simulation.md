# Running the Simulation

After the [setup](preCICE_Setup) is complete, we are ready to run the coupled simulation.
We need to start two terminals, one for each solver that we use — in our case SU2 for the fluid simulation and CalculiX for simulating the solid flap.
In each terminal we start a simulation, the order in which they are started is not important.
The solver we start first will run until it needs to communicate with the other one and wait until it receives the required data.

The CalculiX simulation is started by the following command:

```
ccx_preCICE -i flap -precice-participant Calculix
```

Here -i is used to specify the configuration file for CalculiX `flap.inp`, and the name provided to -precice-participant must match the name defined in config.yml.
We see this output while CalculiX waits for SU2 to start

[[images/calculixWaiting.png]]

We can now start SU2 in another terminal by typing:
```
SU2_CFD euler_config_coupled.cfg
```
or for running SU2 in parallel (using two processes) by typing:
```
mpirun -n 2 SU2_CFD euler_config_coupled.cfg
```
and the coupled simulation starts to run.

[[images/screen1.png]] 
While the simulation is running, we can observe output from both solvers, as well as preCICE, indicating convergence and coupling steps taken. This particular simulation should take around 4 minutes to complete.

Note that when SU2 is executed in parallel, no flow solution files are written directly. After the simulation has finished they need to be produced by merging the results from all invoked processes. This is done by the following command (**not necessary if SU2 is executed with only one process**):
```
SU2_SOL euler_config_coupled_mergeSolution.cfg
```

For the convenience of the user, we also provide the simple bash scripts `runFluid`, `runSolid`, and (alternatively) `Allrun`. You can also use them as `runFluid -parallel` or `Allrun -parallel` to start SU2 in parallel.