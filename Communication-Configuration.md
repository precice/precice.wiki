This new page with additional information on Communication will become available soon. In the meantime, feel free to [contact us](https://www.precice.org/resources/#contact) for any questions!

For each two participants that should exchange data, you have to define a m2n communication, for example like this:
```xml
<m2n:sockets from="MySolver1" to="MySolver2" exchange-directory="../"/>
```
This establishes an `m2n` (i.e. parallel) communication channel based on TCP/IP `sockets` between `MySolver1` and `MySolver2`. The alternative is to use MPI ports (an MPI 2.0 feature):
 ```xml
<m2n:mpi .../>
```
MPI ports do have robustness issues depending on the MPI implementation ...