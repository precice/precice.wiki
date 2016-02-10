## Equation Coupling
The partitioned interface-coupling of single physics solvers boils down to the solution of a non-linear fixed-point equation

    H(x) = x,  <=>   R(x) = H(x) - x = 0. 

While pure Picard-iteration or constant- and dynamic Aitken's underrelaxation may be sufficient for loosely coupled problems with minor instabilities those simple methods are very likely to diverge for problems with strong instabilities/oscillations. In this case, the Picard-iteration can be enriched with a number of fixed-point acceleration methods that improve stability and convergence speed. 

Based on input/output relations, these methods try to approximate the inverse Jacobian of the residual operator of the non-linear coupling equation and perform Newton like update steps. Three different Types of fixed-point acceleration methods are available within preCICE and offer a whole range of alternatives and sub-methods.

* Anderson Acceleration (IQN-ILS)
* [Generalized Broyden (IQN-IMVJ)] (Generalized Broyden Post-Processing (IMVJ))
* [Manifold Mapping - A Multi-Level Post Processing Method] (Manifold Mapping - A Multi-Level Post Processing Method)

**Anderson Acceleration** assumes a initial guess **J_inv^0 = 0** and solves the least squares problem 

    J_inv V = W,  s.t.  || J_inv ||_F --> min
where W = [(H(x^i) - H(x^k))_i=0..k-1] and V = [(R(x^i) - R(x^k))_i=0..k-1] are the matrices that store the input/output relations from previous iterations. The Jacobian update reads 

    J_inv := W(V^T*V)^-1 * V^T    and   
    x_k+1 = H(x) + W(V^T * V)^-1 * V^T * (-R(x^k)).
Hence, the Anderson Acceleration method is **matrix free** and of low computational costs. Re-using information from previous time steps can in some cases improve the convergence speed considerably. However, the optimal parameter **R** of retained old time steps in the matrices **V** and **W** is highly problem dependent and has to be tuned in a costly try and error process.

**Generalized Broyden** methods explicitly build the Jacobian matrix and minimize the difference of the inverse Jacobian to a initial guess **J_inv^0 != 0** from the old time step within each rank-k update. The least squares problem reads

    J_inv V = W,  s.t.  || J_inv - J_prev ||_F --> min
Thus, the Jacobian update can be written as
    
    J_inv := J_prev + (W - J_prev*V)*(V^T*V)^-1 * V^T    and   
    x_k+1 = H(x) + J_prev*(-R(x^k)) + (W - J_prev*V)(V^T * V)^-1 * V^T * (-R(x^k)).

Obviously, this method has a substantially higher computational cost and storage requirement. However, due to the implicit incorporation of information from previous time steps within the minimization condition, this method renders the costly tuning of the parameter **R** of re-used old time steps redundant. 
