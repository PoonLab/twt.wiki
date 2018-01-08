## Description

The simulation comprises *fixed* and *random* events. 

Fixed events can correspond to:
* Sampling lineages from a host/compartment
* A transmission event between hosts in the case of an input user tree.

Random events may consist of:
* The coalescence of lineages within a host/compartment
* A transmission event between hosts/compartments
* A migration event between hosts/compartments

## Pseudocode
1. Generate CompartmentType, Compartment and Lineage objects from user inputs (YAML and/or Newick tree).
2. Initialize the list of fixed events.
  * Add lineage sampling events from Lineage objects.
  * If the user input includes a tree (host tree) then add transmission events, and go to step X.
  * If the user input does *not* include a host tree, then transmission events must be simulated first before coalescence (and migration).
3. Simulate transmission events and fix them to the timeline of lineage sampled events. 
  For each CompartmentType:
  * Enumerate active compartments, including Unsampled Hosts (U) at time *t*=0.
  * Enumerate active lineages of Infected (I), pairs of active lineages within hosts at time *t*=0.
  * Enumerate number of Susceptibles (S) at time *t*=0.
4. Begin main loop 
  * Compute total event rate from the sum of all I and U compartments with the current number of S compartments
  * Sample waiting time from exponential distribution of the negative total event rate, and update time *t*.
  * Sample event type
  * Update infection time or source of sampled compartments, and update the number of S, I, and U.
  * Stop if I = 1, else continue loop.
5. 
