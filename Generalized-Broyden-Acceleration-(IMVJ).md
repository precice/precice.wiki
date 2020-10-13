## Basic Theory

**Generalized Broyden** methods explicitly build the Jacobian matrix and minimize the difference of the inverse Jacobian to a initial guess **J_inv^0 != 0** from the old time window within each rank-k update. The least squares problem reads

    J_inv V = W,  s.t.  || J_inv - J_prev ||_F --> min
Thus, the Jacobian update can be written as
    
    J_inv := J_prev + (W - J_prev*V)*(V^T*V)^-1 * V^T    and   
    x_k+1 = H(x) + J_prev*(-R(x^k)) + (W - J_prev*V)(V^T * V)^-1 * V^T * (-R(x^k)).

Obviously, this method has a substantially higher computational cost and storage requirement. However, due to the implicit incorporation of information from previous time windows within the minimization condition, this method renders the costly tuning of the parameter **R** of re-used old time windows redundant. 

### 1. preCICE Configuration ###
To use Generalized Broyden method as acceleration, the tag ```<acceleration:IQN-IMVJ> ... </acceleration:IQN-IMVJ>``` needs to be added to the preCICE config within the ```<coupling-scheme:XX>``` tag. A whole number of further tags allow to configure and tune the method as explained in the following:
 * ```<initial-relaxation value="0.1" enforce="false"/>``` sets the underrelaxation factor for the very first iteration in the first time window, where we do not have enough information to build the difference matrices **V** and **W**. The attribute ```enforce``` steers whether the method uses underrelaxation in the first iteration of each time window or rather re-uses the matrices **V** and **W** from the previous converged time window for the first update.
 * ```<max-used-iterations value="30"/>``` controls the maximum number of columns within the matrices **V** and **W**. Old columns are discarded if this upper bound is exceeded. 
 * ```<time-windows-reused value="0"/>``` specifies the number of reused time windows **R**. This number is highly problem dependent, but `0` should be a good value for IMVJ.
 * ```<filter type="QR2" limit="1e-2"/>``` This tag allows to define a [filter](Filter Alternatives for the Least Squares System) that maintains good conditioning of the least-squares system, i.e., deletes linear dependent or contradicting columns in the matrices **V** and **W**. 
 * ```<preconditioner type="constant"/>``` A [preconditioner](Preconditioner for the Least-Squares System) is only needed for the vectorial coupling scheme. If you use a residual-based preconditioner and the SVD decomposition of the Jacobian, make sure to freeze the preconditioner after one step via the `freeze-after` option, see [XML Reference]([https://github.com/precice/precice/wiki/XML-Reference). Otherwise the SVD decomposition is not meaningful which can lead to convergence issues.
 * ```<imvj-restart-mode type="RS-SVD" chunk-size="8" truncation-threshold="1e-4" reused-time-windows-at-restart="0"/>``` The IMVJ method comes with a number of restart variants with different convergence properties that allow for a Jacobian alternative to the IMVJ method.

A generic configuration of the IMVJ as acceleration could read as follows
```xml
<acceleration:IQN-IMVJ always-build-jacobian="false" >
  <data name="DisplacementDeltas" mesh="SOLIDZ_Mesh" scaling="1.0"/>
  <data name="Forces" mesh="SOLIDZ_Mesh" scaling="10000.0"/>
  <initial-relaxation value="0.1" enforce="false"/>
  <max-used-iterations value="30"/>
  <time-windows-reused value="0"/>
  <preconditioner type="constant"/>
  <filter type="QR2" limit="1e-2"/>
  <imvj-restart-mode type="RS-SVD" chunk-size="8" truncation-threshold="1e-4" reused-time-windows-at-restart="0"/>
</acceleration:IQN-IMVJ>
```

### 2. Efficient Update ###
The Jacobian update within the IMVJ method is a very costly process, most notably the assembly of the large (n x n) Jacobian matrix.

    J_inv = J_prev + (W - J_prev*V)(V^T * V)^-1V^T = J_prev + Wtil * Z, 
    where Z = (V^T*V)^-1V^T is the pseudo inverse of V
As the initial guess **J_prev** (i.e. approximation of the inverse Jacobian from the old time window) is only updated if convergence for a time window is achieved, we do not need to build the Jacobian in each iteration, but it suffices to perform the costly multiplications only for the last iteration. Thus, we change the order of  multiplication such that only (cheap) matrix-vector products are required per iteration:
    
    [ J_prev*(-res) ] + [Wtil * [Z * (-res)] ]
      '----- 1 -------'           '----- 2 ----'
                          '-------- 3 ---------'
Furthermore, the matrix **Wtil** is not re-computed in each iteration but also updated, exploiting the fact, that the matrices **V** and **W** grow by one column in each iteration. 

     Wtil(:,0) = W(:,0) - J_prev * V(:,0)
If columns are deleted from matrices **V** and **W**, the same column is deleted from **Wtil**. If a convergence is achieved within one time window, the matrix **Wtil** needs to be rebuild, as the Jacobian changes and thus the columns in **Wtil** are outdated.

By default, the IMVJ runs in *efficient update mode*. However, one can return to the inefficient update by setting the attribute ```always-build-jacobian="true"``` for purpose of run-time comparison or validation.

### 3. IMVJ Restart-Mode
The fact that the Jacobian matrix needs to be stored in explicit form renders the IMVJ method impractical for most real world scenarios, as the memory requirement and computational cost are enormous - even on parallel machines. This motivates the introduction of several restart alternatives for the IMVJ method. 

Starting from the idea from the *efficient update* we go one step further and store the matrices **Wtil^q** and **Z^q** from the converged configurations for the last **M** time windows. As before, the matrix **Wtil** is updated, by computing and adding one additional column per iteration

    add column: Wtil(:,0) = W(:,0) - sum_q [ Wtil^q * ( Z^q * V(:,0)) ]
                                             |--- J_prev ---|
or re-built if convergence is achieved: 

    re-compute Wtil: Wtil = W - sum_q [ Wtil^q * (Z^q*V) ]
                                      |--- J_prev ---|
The update **dx** is computed as follows:

    dx = - sum_q=0^M [ Wtil^q * (Z^q*res) ] - Wtil^k*(Z^k*res)

There are three different alternatives for the restart of the IMVJ after **M** time windows, that differ in the amount of information that is transferred across chunk borders:

* RS-0 (restart-ZERO): All matrices **Wtil^q** and **Z^q** are dropped and IMVJ is restarted with **J_prev = 0** and zero information.
* RS-LS (restart-LeastSquares): All matrices are dropped. A initial guess **J_prev = W(V^TV)^-1V^T** is computed from the IQN-ILS Jacobian update, explicitly re-using past information in the matrices **V_RS** and **W_RS**. The attribute ```reused-time-windows-at-restart``` controls the number of reused time windows in the least-squares system at restart. We do only use the five initial iterations from each time window. If a filter is specified for the least-squares system of the acceleration method, the same filter is applied for the LS system of the restart. 
* RS-SVD (restart-SingularValueDecomposition): All matrices are dropped. Though, a truncated SVD factorization of the Jacobian is maintained and updated by rank-k updates at restart, i.e.,


        PSI * SIGMA * PHI^T <-- PSI * SIGMA * PHI^T + Wtil^q * Z^q
and the matrices are initialized with ```Wtil^0 := PSI``` and ```Z^0 := SIGMA*PHI``` at restart. The attribute ```truncation-threshold``` controls the truncation of the SVD factorization, i.e., cut off if ```sigma(i) < truncation-threshold * sigma(1)```.


The attribute ```chunk-size``` sets the number of time windows **M** after that a restart for the IMVJ method is triggered.
