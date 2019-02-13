:construction: Under construction :construction: 

* preCICE also uses MPI for communication between different participants, but also for communication between ranks of the same participant.
* Good question: who initializes/finalizes MPI?
* How do we do it?
   * preCICE only initializes MPI if not already initialized
   * preCICE only finalizes MPI only if it was also initialized by preCICE
* What to do in the adapter?
   * Initialize preCICE after your MPI
   * Finalize preCICE before your MPI
   * See a code snippet describing this