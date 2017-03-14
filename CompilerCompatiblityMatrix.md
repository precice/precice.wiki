| Compiler              | Modules etc                    | MPI           |                  Boost | System        | Result                                                       |
| --------              | ------------                   | ---           |                 ------ | ------        | ------                                                       |
| gcc 5.4.0             | mpic++                         | OpenMPI 1.10.2| 1.63                   | makis laptop  | OK |
| gcc 4.9.2 -std=c++11  | petsc=off                      | off           | boost_inst / 1.57-arch | florian local | OK                                                           |
| gcc 4.9.2 -std=c++11  | mpic++,petsc=off               | off           | boost_inst / 1.57-arch | florian local | OK                                                           |
| gcc 4.9.2 -std=c++11  | petsc=off                      | off           |                   1.57 | florian local | Multiple defintions in /boost/once_atomic.cpp during linking |
| gcc 4.9.2 -std=c++11  | petsc=off                      | off           |                   1.55 | florian local | Multiple defintions in /boost/once_atomic.cpp during linking |
| gcc 4.9.2 -std=c++11  | petsc=off                      | off           |                   1.53 | florian local | OK                                                           |
| gcc 4.9.2 -std=c++11  | mpic++,OpenMPI 1.8.3,petsc=off | OpenMPI 1.8.3 |                   1.53 | florian local | OK                                                           |
| gcc 4.8.2 -std=c++11  | petsc=off, python=off | OpenMPI 1.6.5 | boost_inst /        1.54 | benjamin laptop | OK  
| gcc 4.6.3   | petsc=off, python=off | mpich2-1.4.1 | 1.45 | atsccs31 | OK, but only without c++-11       
| gcc 4.8.2   | petsc=off, python=off, compiler=mpic++ | mpich2-1.4.1 | 1.53 | atsccs31 | OK                                                           |
| icc 14.0.3 -std=c++11 | mpicc,gcc/4.8,python=off       | mpi.intel/4.1 |                   1.57 | SuperMuc      | Multiple defintions in /boost/once_atomic.cpp during linking |
| icc 14.0.3 -std=c++11 | mpicc,gcc/4.8,python=off       | mpi.intel/4.1 |                   1.55 | SuperMuc      | Multiple defintions in /boost/once_atomic.cpp during linking |
| icc 14.0.3 -std=c++11 | mpicc,gcc/4.8,python=off       | mpi.intel/4.1 |                   1.54 | SuperMuc      | Multiple defintions in /boost/once_atomic.cpp during linking |
| icc 14.0.3 -std=c++11 | mpicc,gcc/4.8,python=off       | mpi.intel/4.1 |                   1.53 | SuperMuc      | OK 
| icc 14.0.3  | petsc=off, python=off       | mpi.intel/4.1 |                   1.45 | MAC-Cluster      | OK                                                           |
| Apple LLVM version 7.3.0 (clang-703.0.29) | petsc=off, python=off | OpenMPI 1.10.0 | 1.59 | alexander laptop (Apple) | OK