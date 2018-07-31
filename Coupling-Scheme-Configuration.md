A coupling scheme describes the logical execution order of two participants. For coupling more than two participants, please see [here](Multi-Coupling-Configuration).

A coupling scheme can be either serial or parallel and either explicit or implicit. Serial refers to the staggered execution of one participant after the other. Parallel, on the other hand, refers to the simultaneous execution of both participants. With an explicit scheme, both participants are only executed once per timestep. With an implicit scheme, the participants are are executed multiple times until convergence. 

## Explicit Coupling Schemes

For a serial-explicit coupling scheme, your configuration could look as this: 
```xml
<coupling-scheme:serial-explicit>
  <participants first="MySolver1" second="MySolver2"/>
  <max-timesteps value="20"/>
  <timestep-length value="1e-3"/>
  <exchange data="Forces" mesh="MyMesh2" from="MySolver2" to="MySolver1"/>
  <exchange data="Temperature" mesh="MyMesh2" from="MySolver1" to="MySolver2"/>
</coupling-scheme:serial-explicit>
```

With the `participants` tag, you define which participants are coupled in this scheme. For a serial scheme, the `first` participant is computed before the `second` one. For a parallel-explicit scheme, simply write:
```xml
<coupling-scheme:parallel-explicit>
  <participants first="MySolver1" second="MySolver2"/>
  ...
</coupling-scheme:parallel-explicit>
```
Now, the `first` and the `second` participant are executed at the same time. Actually, it makes no real differences who is who here (it will make a difference for implicit coupling, but that's described further down). 

With `max-timesteps`, you obviously say how many timesteps you want to simulate. Alternatively, you can use
```xml
<max-time value="1.0"/> 
```
Afterwards
```c++
precice.isCouplingOngoing()
```
will return false and `precice.finalize()` should be called (compare the [adapter example](Adapter-Example)).  

With `timestep-length`, you can define the coupling timestep size. If a participant uses a smaller one it will subcycle until this _window_ size is reached. More details, you can find [here](Adapter's-Time-Step-Sizes). 

Finally, with `exchange`, you need to define which data values should be exchanged within this coupling scheme:
```xml
<exchange data="Forces" mesh="MyMesh2" from="MySolver2" to="MySolver1"/>
```
`mesh` needs to be a mesh that both participant `use`, typically one participant provides the mesh and the other receives it, as we explained [earlier](Basic-Configuration).

## Implicit Coupling Schemes
... coming soon

```xml
      <coupling-scheme:parallel-implicit>
         <participants first="NASTIN" second="SOLIDZ"/>
         <max-timesteps value="20"/>
         <timestep-length value="1e-3" valid-digits="8"/>
         <exchange data="Forces" mesh="SOLIDZ_Mesh" from="NASTIN" to="SOLIDZ"/>
         <exchange data="Displacements" mesh="SOLIDZ_Mesh" from="SOLIDZ" to="NASTIN"/>
         <max-iterations value="100"/>
         <relative-convergence-measure limit="1e-4" data="Displacements" mesh="SOLIDZ_Mesh"/>
         <relative-convergence-measure limit="1e-4" data="Forces" mesh="SOLIDZ_Mesh"/>
         <post-processing:IQN-ILS>
            <data name="Displacements" mesh="SOLIDZ_Mesh"/>
            <data name="Forces" mesh="SOLIDZ_Mesh"/>
            <preconditioner type="residual-sum"/>
            <filter type="QR1" limit="1e-6"/>
            <initial-relaxation value="0.1"/>
            <max-used-iterations value="30"/>
            <timesteps-reused value="2"/>
     </post-processing:IQN-ILS>
   </coupling-scheme:parallel-implicit>
```





Coupling more than two participants