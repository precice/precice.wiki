🚧 **This page is under construction** 🚧 

As preCICE is designed for HPC, adapter developers often have to deal with distributed meshes. Note that there is no "golden bullet". Depending on the API of the adapted solver and the parallalization approach different strategies might work. Therefore, in the following we want to give examples how one can deal with distributed meshes.

## General Setup

We will focus on distributed meshes as they are used in finite element codes, such as FEniCS or deal.II. In a distributed memory parallelization, the ranks usually only own a fraction of the mesh. At the interface between two partitions of the mesh this usually leads to the definition of "ghost layers", where vertices or elements owned by one rank have to be communicated to another one in order to make sure that all the information needed for the computations is available. This setup is not only relevant for the internal degrees of freedom, but also for the coupling mesh of preCICE. In the following we want to discuss strategies how preCICE can be used in such a situation and how we can deal with "ghost vertices".

## Use a `read_mesh` and a `write_mesh`

## Use a single `mesh` and duplicate ghost vertices

## Use a single `mesh` and communicate ghost vertices inside adapter


