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
  * If the user input includes a tree (host tree) then add transmission events.
3. Initialize the list of random events.
  * Enumerate active compartments, including unsampled hosts.
  * Enumerate active lineages, pairs of active lineages within hosts
3. Begin main loop
  * 
  * Compute total rate from the sum of all 
  * 
4. 
