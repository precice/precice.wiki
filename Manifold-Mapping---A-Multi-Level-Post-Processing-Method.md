# Manifold Mapping - A Multi-Level Post Processing Method #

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

### Limitations and Restrictions ###
The current implementation is restricted to exactly two participants, i.e., both participants have to provide the functionality to evaluate the original problem and to evaluate a surrogate or reduced order model of the original problem. This however limits the parallel scalability of the approach, as the surrogate model evaluation of the participant does not scale well on a high number of processors (assumed to be cheap).

### Requirements for the Single-Physics Solvers ###
Two solvers to be coupled with preCICE using the manifold mapping post processing method must meet the following requirements:
* provide a interface to evaluate one time step for the original problem `f(x)` as well as one time step for the surrogate or reduced order model problem `c(x)`.
* provide data mapping functionality `p` and `p^-1` to map between the coarse and fine representations of coupling variables.

### Features included in preCICE ###
* data mapping between the fine representations of coupling data of both participants
* data mapping between the coarse representation of coupling data of both participants
* coarse model optimization methods, i.e., quasi-Newton solvers like the IQN-ILS and IQN-IMVJ.
* the manifold mapping scheme of repeated coarse model optimization interlaced with re-computation of the coarse model design specification until convergence of the overall coupling is achieved.

## Technical Aspects - Solver Adapters and Configuration of preCICE ##