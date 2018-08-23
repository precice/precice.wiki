This new page with additional information on Communication will become available soon. In the meantime, feel free to [contact us](https://www.precice.org/resources/#contact) for any questions!

# The m2n tag

For each two participants that should exchange data, you have to define an m2n communication, for example like this:
```xml
<m2n:sockets from="MySolver1" to="MySolver2" exchange-directory="../"/>
```
This establishes an `m2n` (i.e. parallel) communication channel based on TCP/IP `sockets` between `MySolver1` and `MySolver2`. 

For certain systems, you need to specify the network over which the TCP/IP sockets get connected: `network="..."`. It defaults to `"lo"`. For some clusters, you could use the infiniband, e.g. `"ib0"`. Also for macOS, you need a [special case](macOS).  

The alternative to TCP/IP sockets are MPI ports (an MPI 2.0 feature):
 ```xml
<m2n:mpi .../>
```
As the ports functionality is not a highly used feature of MPI, it has robustness issues for several MPI implementations, [for example for OpenMPI](https://github.com/precice/precice/wiki/Tests#troubleshooting). In principle, MPI gives you faster communication roughly by a factor of 10, but for most applications, you will not feel any difference as both are very fast. We recommend to use `sockets`. 

Which participant is `for` and which one `to` makes almost no difference and cannot lead to deadlock. Only for massively parallel runs, it can make a performance difference at initialization. For such cases, [ask us for advice](https://www.precice.org/resources/#contact).

The `exchange-directory` should point to the same location for both participants. We use this location to exchange hidden files with initial connection information. It defaults to `"."`, i.e. both participants need to be started in the same folder. 

Finally, if at least one of both participants runs in serial, you need to specify:
´´´xml
distribution-type="gather-scatter"
´´´xml
If both run in parallel, do not set this option as it leads to performance degradation. We are currently working on an automatic choice. 

# The master tag

For parallel participants, you not only need communication between participants, but you also need communication within each participant. You can specify this with:
```xml
<participant name="MySolver1"> 
...
<master:mpi-single/>   
...
</participant>
``` 
The choice `mpi-single` will simply copy the participant's MPI communicator. We recommend to use this option. Only if you built preCICE without MPI at all (due to incompatibility) you could use `sockets` here as well. 

If you **run a participant in serial** do not set the `master` tag at all. Again, we are currently working on an automatic choice.

If you face any problems with establishing the communication, have a look [here](Problems-with-Establishing-the-Communication). 