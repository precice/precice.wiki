### Introduction

This tutorial explains the basic concepts of using PreCICE to couple two functionally-independent solvers to compute the solution to a Fluid-Structure Interaction problem. The test case is a simple one-dimensional flow through a deformable artery. [Click here] (Case_Description) for a detailed description of the case.

### Configuration File

With the problem statement defined, the next task is to pick solvers for the solid and fluid domains, and couple them using PreCICE. The details of this coupling are specified to PreCICE through a Configuration File. [Click here] (Configuration File (Serial)) for a detailed explanation of this configuration file.

### Solver APIs

We saw that the configuration file is responsible for defining how the two solvers interact with one another. But for each solver, an Application Programming Interface (API) is needed that defines the way it interacts with the PreCICE environment.

* [Click here] (Fluid Solver_API) for the Fluid Solver API explanation.
* The Structure Solver API is very similar to the other, the main difference being in the solver.