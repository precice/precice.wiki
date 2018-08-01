Post Processing refers to methods to accelerate the fix-point interface iteration. Three different types of <tt>post-processing</tt> can be configured: <tt>constant</tt> (constant under-relaxation), <tt>aitken</tt> (adaptive under-relaxation), and various quasi-Newton variants (<tt>IQN-ILS</tt>, <tt>IQN-IMVJ</tt>).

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

The configuration for constant under-relaxation is straight-forward. The only parameter to be configured is the under-relaxation factor <tt>relaxation</tt>.

**Specific configuration for Aitken under-relaxation**

As Aitken under-relaxation adapts the under-relaxation factor in every iteration based on current residuals, we define an initial relaxation factor <tt>initial-relaxation</tt>, only.

**Specific configuration for quasi-Newton**

For quasi-Newton, the configuration is more involved and requires some attention to achieve good performance. In the following, we list the options and parameters to be chosen and give hints on good and bad combinations of choices:
* Pick a quasi-Newton variant from the following choices: <tt>IQN-ILS</tt>, <tt>IQN-IMVJ</tt>
* If parallel coupling is used and, thus, several physical fields are subject to post processing, an equal weighting in the resulting combined vector has to be ensured. This is done by defining a <tt>preconditioner</tt>. As a <tt>type</tt>, we recommend to use residual-sum.
* To ensure linear independence of columns in the multi-secant system for Jacobian estimation, a <tt>filter</tt> can be used. The <tt>type</tt> can be chosen as <tt>QR1</tt> or <tt>QR2</tt>. In addition to <tt>type</tt>, a threshold for linear dependency, <tt>limit</tt> has to be defined. In most cases, the filter efficiency is not very sensitive with respect to <tt>limit</tt>. We recommend to start with values between 1e-3 and 1e-2. A filter should be used with all quasi-Newton variants. We recommend to start with <tt>QR2</tt> as it proved to be more robust in our applications. If the respective line of the configuration file is omitted, no filter is applied. 
* In the first iteration, quasi-Newton methods don’t provide an estimate for the Jacobian yet. Thus, the first iteration is an under-relaxed fixed-point iteration, for which we have to define the parameter <tt>initial-relaxation</tt>. We recommend to not choose a too large value (or even 1), as this renders the information from the first iteration too coarse for the calculation of a good Jacobian estimate.
* The parameter <tt>max-used-iterations</tt> specifies the maximum number of previous iterations used to generate the data basis for Jacobian estimation. In particular for small simulations with only few degrees for freedom, this is an important parameter. It should be chosen to be smaller than or equal to the total number of degrees of freedom at the interface.
* For large-scale simulations, the parameter <tt>timesteps-reused</tt> is more important. It defines the number of previous time steps, from which information is included in the data base for Jacobian estimation. Note that, as we don’t know the number of iterations per time step a priori, this is not equivalent to max-used-iterations. For <tt>IQN-IMVJ</tt>, this parameter can be set to 0 as information from past time-steps is implicitly used in the modified Jacobian norm minimization. For <tt>IQN-ILS</tt>, this parameter is a very important tuning parameter, in particular if no filtering or filtering with a very low threshold is used. The optimum highly depends on the application, the used solvers and also the grid resolution. We recommend to choose a rather large value (10-30) and combine it with effective filtering (e.g., <tt>QR2</tt> with limit 1e-2) as a starting point for further optimization. With increasing degree of non-linearity of the considered application, the optimal value for <tt>timesteps-reused</tt> is expected to decrease.

For details on the numerical methods, please have a look [here](Quasi-Newton-Post-Processing-Methods). Feel free to [contact us](https://www.precice.org/resources/#contact) for any questions!