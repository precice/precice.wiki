Post Processing refers to methods to accelerate the fix-point interface iteration. For details on the respective numerical methods, please have a look here. Three different types of post processing can be configured: constant (constant under-relaxation), Aitken (adaptive under-relaxation), and various quasi-Newton variants (IQN-ILS, IQN-IMVJ).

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
**Data fields for post processing**

For each post processing, the interface field subject to post processing has to be specified. For serial coupling, this is supposed to be the physical interface data written by the last solver in the respective fixed-point iteration. E.g., for fluid-structure interaction, if we first execute the flow solver with given interface displacements followed by the structure solver taking forces from the flow solver and computing new interface displacements, the data field for post-processing would be the displacements. For parallel coupling, the output of all solvers is subject to post processing. Thus,
for our fluid-structure example, we would have to set both displacements and forces as data for post processing. 

**Specific configuration for constant under-relaxation**

The configuration for constant under-relaxation is straight-forward. The only parameter to be configured is the under-relaxation factor relaxation.

**Specific configuration for Aitken under-relaxation**

As Aitken under-relaxation adapts the under-relaxation factor in every iteration based on current residuals, we define an initial relaxation factor initial-relaxation, only.
Specific configuration for quasi-Newton
For quasi-Newton, the configuration is more involved and requires some attention to achieve good performance. In the following, we list the options and parameters to be chosen and give hints on good and bad combinations of choices:
* Pick a quasi-Newton variant from the following choices: IQN-ILS, IQN-IMVJ
* If parallel coupling is used and, thus, several physical fields are subject to post processing, a method ensure equal weighting in the resulting combined vector has to be ensured. This is done by defining a preconditioners type. We recommend to use residual-sum.
* To ensure linear independence of columns in the multi-secant system for Jacobian estimation, filters are used. Filter type can be chosen as QR1 or QR2. If the respective line of the configuration file is omitted, no filter is applied. In addition to filter type, a threshold for linear dependency has to be defined (limit). We recommend to start with QR2 as it proved to be more robust in our applications. In most cases, the filter efficiency is not very sensitive with respect to the limit. We recommend to start with values between 1e-3 and 1e-2. A filters should be used with all quasi-Newton variants.
* In the first iteration, quasi-Newton methods don’t provide an estimate for the Jacobian yet. Thus, the first iteration is an under-relaxed fixed-point iteration, for which we have to define the parameter initial-relaxation. We recommend to not choose a too large value (or even 1), here as this renders the information from the first iteration too coarse for the calculation of a good Jacobian estimate.
* The parameter max-used-iterations specifies the maximum number of previous iterations used to generate the data basis for Jacobian estimation. In particular for small simulations with only few degrees for freedom, this is an important parameter. It should be chosen to be smaller or equal the total number of degrees of freedom at the interface.
* For large-scale simulations, the parameter timesteps-reused is more important. It defines the number of previous time steps, from which information is included in the data base for Jacobian estimation. Note that, as we don’t know the number of iterations per time step a priori, this is not equivalent to max-used-iterations. For IQN-IMVJ, this parameter can be set to 0 as information from past time-steps is implicitly used in the modified Jacobian norm minimization. For IQN-ILS, this parameter is a very important tuning parameter, in particular if no filtering or filtering with a very low threshold is used. The optimum highly depends on the application, the used solvers and also the grid resolution. We recommend to choose a rather large value (10-30) and combine it with effective filtering (e.g., QR2 with limit 1e-2) as a starting point for further optimization. With increasing degree of non-linearity of the considered application, the optimal value for timesteps-reused is expected to decrease.

For details on the numerical methods, please have a look [here](Quasi-Newton-Post-Processing-Methods). Feel free to [contact us](https://www.precice.org/resources/#contact) for any questions!