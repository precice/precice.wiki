* #### [Anderson Acceleration (IQN-ILS)]
* #### [Generalized Broyden (IQN-IMVJ)] (Generalized Broyden Post-Processing (IMVJ))
* #### [Manifold Mapping - A Multi-Level Post Processing Method] (Manifold Mapping - A Multi-Level Post Processing Method)


### Algorithmic Level, Concept ###
The manifold mapping method is a stabilizing and accelerating post processing method of the applied coupling scheme, based on a multi-level approach. It follows the general defect correction idea/concept. With a two level approach, it basically consists of two major steps that are repeated until convergence is achieved: First, solving a optimization problem with respect to a certain design specification `q_k` on a surrogate or reduced order model `c(x)` of the original problem which is assumed to be cheap.

    x_k+1 = argmin_x || c(x) - q_k ||
Secondly, using the optimization result from the coarse problem to evaluate to original problem `f(x)` and finally updating the design specification for the coarse optimization via a affine mapping, using the so called manifold mapping matrix `T_k`.

    q_k = c(x_k) - T_k( f(x_k) - q )
This matrix is estimated throughout the manifold mapping iterations.
    
The algorithm includes/requires the following main steps:
* Data mapping routines between the fine and the surrogate model of the problem
* Data mapping routines between the fine problem representations of the participants of the coupling
* A coarse model optimization technique. It is highly recommended to use a powerful acceleration method like for example the quasi-Newton methods IQN-ILS or IQN-IMVJ.
* Repeated solver evaluations for the surrogate as well as for the original problem for all participants.
* singular value decomposition of matrices that store input/output modes of the surrogate and fine model evaluations to compute an estimate of the manifold mapping matrix.
* computation of the surrogate model design specification in each coupling iteration includes several matrix-vector multiplications and SVD decomposition.

***

### Limitations and Restrictions ###
The current implementation is restricted to exactly two participants, i.e., both participants have to provide the functionality to evaluate the original problem and to evaluate a surrogate or reduced order model of the original problem. This however limits the parallel scalability of the approach, as the surrogate model evaluation of the participant does not scale well on a high number of processors (assumed to be cheap).

***

### Requirements for the Single-Physics Solvers ###
Two solvers to be coupled with preCICE using the manifold mapping post processing method must meet the following requirements:
* provide a interface to evaluate one time step for the original problem `f(x)` as well as one time step for the surrogate or reduced order model problem `c(x)`.
* provide data mapping functionality `p` and `p^-1` to map between the coarse and fine representations of coupling variables.

***

### Features included in preCICE ###
* data mapping between the fine representations of coupling data of both participants
* data mapping between the coarse representation of coupling data of both participants
* coarse model optimization methods, i.e., quasi-Newton solvers like the IQN-ILS and IQN-IMVJ.
* the manifold mapping scheme of repeated coarse model optimization interlaced with re-computation of the coarse model design specification until convergence of the overall coupling is achieved.

***
***



## Technical Aspects - Solver Adapters and Configuration of preCICE ##
The following technical aspects on how to write the solver adapters and the way preCICE should be configured to apply the manifold mapping post processing are given for the tutorial scenario, the one-dimensional elastic tube. 

### 1. preCICE Configuration ###

In addition to the fine model coupling data vectors, we have to add coupling data vectors for the coarse model, i. e., data vectors that store the input and output for the coarse model evaluations. Please note that the length of the coarse model data vectors is exactly the same as for the fine model data vectors, as the all computations within the manifold mapping are done with respect to the fine resolution. The solver itself is responsible for the mapping between the fine and coarse data structures it reads and writes to preCICE.

```xml
 <!-- Data fields that are exchanged between the solvers -->
 <!-- fine model coupling data -->
 <data:vector name="Stresses"/>
 <data:vector name="Displacements"/>

 <!-- coarse model coupling data -->
 <data:vector name="Coarse_Stresses"/>
 <data:vector name="Coarse_Displacements"/>
```
This is visible from the definition of the meshes, where we add the coarse model coupling data vectors to the fine model meshes of the participants.

```xml
<!-- A common mesh that uses these data fields -->
<!-- fine model meshes -->
<mesh name="Fluid_Nodes">
  <use-data name="Displacements"/>
  <use-data name="Stresses"/>
  <use-data name="Coarse_Displacements"/>
  <use-data name ="Coarse_Stresses"/>
</mesh>

<mesh name="Structure_Nodes">
  <use-data name="Displacements"/>   
  <use-data name="Stresses"/>
  <use-data name="Coarse_Displacements"/>
  <use-data name ="Coarse_Stresses"/>
</mesh>
```
For both participants we have to add the read and write data also for the coarse data vectors, i. e., 
```xml
<participant name="FLUID_1D">
  <!-- fine model -->
  <!-- Makes the named mesh available to the participant. Mesh is provided by the solver directly. -->
  <use-mesh name="Fluid_Nodes" provide="yes"/>
  <use-mesh name="Structure_Nodes" from="STRUCTURE_1D"/>
  <!-- Define input/output of the solver.  -->
   <write-data name="Stresses" mesh="Fluid_Nodes"/>
   <read-data  name="Displacements" mesh="Fluid_Nodes"/>
      
   <mapping:nearest-projection direction="write" from="Fluid_Nodes" to="Structure_Nodes" constraint="consistent" timing="initial"/>
   <mapping:nearest-projection direction="read"  from="Structure_Nodes" to="Fluid_Nodes" constraint="consistent" timing="initial"/>

   <!-- NEW -->   
   <write-data name="Coarse_Stresses" mesh="Fluid_Nodes"/>
   <read-data  name="Coarse_Displacements" mesh="Fluid_Nodes"/>
</participant>
```
and likewise for the second participant.

***

For the coupling scheme configuration there are a couple of new features. First of all, the manifold mapping algorithm can still be used with both the serial and the parallel coupling scheme. To communicate the coarse coupling data vectors between preCICE and the participants, we need to add the corresponding `exchange` tags in the coupling scheme config. Also, the convergence measure for the coarse model optimization method needs to be specified.
```xml
<coupling-scheme:parallel-implicit>
  ...
  <!-- fine model exchange data and associated convergence measures -->
  <exchange data="Displacements" mesh="Structure_Nodes" from="STRUCTURE_1D" to="FLUID_1D"  initialize="true"/>
  <exchange data="Stresses"      mesh="Structure_Nodes" from="FLUID_1D" to="STRUCTURE_1D" />
  <relative-convergence-measure  limit="1e-4" data="Stresses"        mesh="Structure_Nodes" level="0" /> 
  <relative-convergence-measure  limit="1e-4" data="Displacements"   mesh="Structure_Nodes" level="0" />

  <!-- coarse model exchange data and associated convergence measures -->
  <exchange data="Coarse_Displacements" mesh="Structure_Nodes" from="STRUCTURE_1D" to="FLUID_1D"  initialize="true"/>
  <exchange data="Coarse_Stresses"      mesh="Structure_Nodes" from="FLUID_1D" to="STRUCTURE_1D"/>  
  <!-- convergence criterion for coarse coupling data needs to be more restrictive -->
  <relative-convergence-measure  limit="1e-5" data="Coarse_Stresses"        mesh="Structure_Nodes"  level="1" />  
  <relative-convergence-measure  limit="1e-5" data="Coarse_Displacements"   mesh="Structure_Nodes"  level="1" />
```
Here, it is absolutely crucial for the manifold mapping algorithm to converge that the convergence measure for the coarse model optimization is stricter than the convergence measure for the overall coupling iteration.

For the configuration of the manifold mapping post processing, the namespace `post-processing:MM` is introduced, offering some distinctions compared to the configuration options for the quasi-Newton solvers:
* there is no initial relaxation needed for manifold mapping, therefore this tag does not exist
* there is a additional tag `<estimate-jacobian />` that switches between the explicit representation and estimation of the manifold mapping Jacobian matrix and the pure matrix-vector product based approach. In particular, the former allows for an implicit re-use of information from previous time steps, similar to the IQN-IMVJ multi-vector method.

The coarse model optimization technique is defined like a post processing method. This recursive configuration allows for a true multi-level approach. Please note, that the data for the manifold mapping is exactly the fine coupling data vectors, while for the coarse model optimization the coarse data vectors are used.

```xml
<post-processing:MM> 
  <!-- PostProcessing always done on the second solver -->
  <data name="Displacements" mesh="Structure_Nodes" scaling="1.0">
  <data name="Stresses" mesh="Structure_Nodes" scaling="1e7">
  <estimate-jacobian value="false"/> 
  <max-used-iterations value="50"/>
  <timesteps-reused value="0"/>
   
  <!-- coarse model optimization method -->         
  <post-processing:IQN-ILS>           
  <data mesh="Structure_Nodes" name="Coarse_Displacements" />
  <data mesh="Structure_Nodes" name="Coarse_Stresses" scaling="1e7" />
  <initial-relaxation value="0.001" enforce="false" />
  <max-used-iterations value="50" />
  <timesteps-reused value="0" />
  <filter name="QR1-filter" singularity-limit="1e-13 "/>
  </post-processing:IQN-ILS>
</post-processing:MM>
```

***




### 2. Modifying the preCICE Solver Adapters ###

The preCICE API has been enriched by two additional interface functions, i. e., `hasToEvaluateSurrogateModel()` and `hasToEvaluateFineModel()`, which tell the respective solver whether it has to evaluate a time step for the original problem or for the reduced order model. The interface function `hasToEvaluateSurrogateModel()` returns true if and only if the coarse model optimization is active and a manifold mapping post processing is used. Hence, the same solver adapter can be used for multi-level based post processing approaches as well as for single level approaches like the known quasi-Newton solvers. 

In general, the responses for the above functions have to be checked previous to the writing and reading process from the solver adapter to preCICE and vice versa and also previous to the model evaluation, i. e., 
```cpp
// read coupling data from preCICE.
// read coarse cplData from preCICE, but on fine mesh
if (interface.hasToEvaluateSurrogateModel()){
  interface.readBlockScalarData(coarseReadData_ID, N_fine, vertexIDs, coarseCplDataOnFineMesh);
}
// read fine cplData from preCICE on fine mesh
if(interface.hasToEvaluateFineModel()){
  interface.readBlockScalarData(fineReadData_ID, N_fine, vertexIDs, fineCplData);
}
```
and
```cpp
// evaluation of one time step for the surrogate model. 
// includes the mapping of coupling data from fine resolution to coarse resolution and vice versa
if(interface.hasToEvaluateSurrogateModel())
{
  // map down:  fine --> coarse 
  downMapping.map(N_fine, N_coarse, coarseCplDataOnFineMesh, cplDataOnCoarseMesh);

  // surrogate model evaluation 
  solver.evaluate(t, tau, cplDataOnCoarseMesh)

  // map up:  coarse --> fine 
  upMapping.map(N_coarse, N_fine, cplDataOnCoarseMesh, coarseCplDataOnFineMesh);

  // write coarse model response to precice
  interface.writeBlockScalarData(coarseWriteData_ID, N_fine, vertexIDs, coarseCplDataOnFineMesh);

  // Write also coarse model response on fine mesh to preCICE.
  // This is necessary, as the pressure values for the current iterate need
  // to be propagated to the second solver.
  interface.writeBlockScalarData(fineWriteData_ID, N_fine, vertexIDs, coarseCplDataOnFineMesh);
}

// fine model evaluation 
if(interface.hasToEvaluateFineModel())
{
  // fine model evaluation
  solver.evaluate(t, tau, fineCplData)

  // write fine model response
  interface.writeBlockScalarData(fineWriteData_ID, N_fine, vertexIDs, fineCplData);
}
```

 ***

### A few Remarks ###
* For the first participant (which is the case for the code snippets above), the coarse model response has to be written to preCICE to both data structures, the coarse coupling data vectors and the fine coupling data vectors. Otherwise, it would be not possible for the second participant to evaluate the fine model response `S2_f(x_k)` based on the result of the coarse model optimization loop `x_k+1` (as the input from the first participant would always be zero or uninitialized). 
Note: `f(x_k) = S2_f( S1_f(x_k) ) - x_k`.
* If one or both of the solvers need coupling data from previous time steps or other secondary data that is modified during the coupling iteration for their evaluation routine, a synchronization of this data has to be done manually. Especially because the fine model is evaluated comparatively seldom, the user has to guarantee, that the secondary data needed by the solver such as velocity or pressure values from previous time steps are mapped and copied from the internal data structures that are associated with the coarse model evaluation.