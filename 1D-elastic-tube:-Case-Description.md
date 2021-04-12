:warning: We moved the most important elements of this page to the preCICE website: https://www.precice.org/tutorials-elastic-tube-1d.html
This page remains here only for archiving purposes

___

The FSI scenario has been taken from [[1](http://www.sciencedirect.com/science/article/pii/S0045794908001466)], and consists of an internal flow in a flexible tube as shown in the figure below, where the flow is unsteady and incompressible. (image from [[2](http://www5.in.tum.de/pub/Gatzhammer2014_preCICE.pdf)])

![schematic](http://i.imgur.com/M1PtLSe.png)

Due to the axisymmetry, the flow can be described by quasi-two-dimensional continuity and the momentum equations are written as:

![equations1](http://i.imgur.com/5OxxCwU.png)

where _a_ is the cross-sectional area (dependent on _x_), _v_ is the flow velocity in the _x_-direction, _p_ is the fluid pressure, and _ρ_ is the fluid density. The structure equations for the tube walls are given by a linear elastic constitutive relation with the scalar circumferential stress:

![equations2](http://i.imgur.com/cUHPG0F.png)

where _E_ is the Young's modulus, and _ρ0_ the circumferential stress at reference position _r0_. The motion of the tube wall is thus limited to the radial direction. The dynamic FSI interface conditions are given by:

![equations3](http://i.imgur.com/LhbYdIt.png)

where _h_ is the thickness of the tube wall.

In the discretization of the scenario, a mesh is created by a one-dimensional tessellation of the tube of length L into N cells, such that each cell is of length ∆_x_ = _L_/_N_. The velocity and pressure unknowns are located at the center of each cell. Central finite differences are used for all terms in the fluid and structure equations besides for the convective flow terms. Here, a first order upwind scheme is used to stabilize the equations. An additional pressure stabilization term is added to the continuity equation. At the in- and outflow boundaries at _x_ = 0 and _x_ = _L_, respectively, a linear extrapolation of values from the cell centers is used. The time discretization for the fluid and structure equations is both done by a first-order backward Euler scheme with time step size ∆t. The final equations are made dimensionless.

To study the behavior of different coupling schemes, two relevant characteristic quantities are used. These are the dimensionless structural stiffness _κ_ and dimensionless time step _τ_, reading:

![equations4](http://i.imgur.com/Mqm6otQ.png)

[1] J.Degroote, P.Bruggeman, R.Haelterman, J.Vierendeels. Stability of a coupling technique for partitioned solvers in FSI applications. *Computers & Structures*, 86(23–24): 2224–2234, 2008.

[2] B. Gatzhammer. Efficient and Flexible Partitioned Simulation of Fluid-Structure Interactions. *Technische Universitaet Muenchen, Fakultaet fuer Informatik*, 2014