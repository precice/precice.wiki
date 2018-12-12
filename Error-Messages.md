In this page you can find some description for common errors.

## Receive failed

```
ERROR: Receive failed: read: End of file
``` 

This error means that the connection for communication crashed while preCICE was sending or receiving data. This happened most probably because the other participant, which you couple to, has crashed. Therefore, please look at the output of the other participant to see what went wrong. 

## Serial and parallel simulations

```
ERROR: You cannot use a master with a serial participant.
```

This error means that you have defined the `<master: ... />` tag in the `precice-config.xml` for a participant that you run in serial.

Note: One user has reported falsely getting this error while using MPICH, which they solved by changing to OpenMPI. We are investigating this.

## Trying to use parallel RBF mapping without PETSc

```
ERROR: Unknown mapping type!
```

Are you trying to use an option such as `mapping:petrbf-thin-plate-splines` in your configuration? You need to have preCICE built with PETSc support for this.

More will follow soon