This new page with additional information on Post-Processing will become available soon. In the meantime, feel free to [contact us](https://www.precice.org/resources/#contact) for any questions!

```xml
<post-processing:constant>
  <data name="Displacements" mesh="SOLIDZ_Mesh"/>
  <relaxation value="0.1"/>
</post-processing:constant>
```

```xml
<post-processing:aitken>
  <data name="Displacements" mesh="SOLIDZ_Mesh"/>
  <initial-relaxation value="0.1"/>
</post-processing:aitken>
```

```xml
<post-processing:IQN-ILS>
  <data name="Displacements" mesh="SOLIDZ_Mesh"/>
  <data name="Forces" mesh="SOLIDZ_Mesh"/>
  <preconditioner type="residual-sum"/>
  <filter type="QR1" limit="1e-6"/>
  <initial-relaxation value="0.1"/>
  <max-used-iterations value="30"/>
  <timesteps-reused value="2"/>
</post-processing:IQN-ILS>
```

For details on the numerical methods, please have a look [here](Quasi-Newton-Post-Processing-Methods).