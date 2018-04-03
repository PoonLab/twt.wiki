A transmission event comprises the following information:
* time of occurrence (in coalescent time)
* source Compartment
* recipient Compartment
* bottleneck size

For now, we assume that the total population size of hosts (*N*) is constant over time.  Suppose there is only one CompartmentType.  At time `0` (the present), the number of sampled infected hosts be *I*, unsampled infected hosts be *I'*, and uninfected hosts be *S*.  *N=I+I'+S* for all times `t`.  Let's say we've sampled two infected hosts at `t=0` (*I=2*) and that there are a total of *N=100* individuals in the population.  

## Transmission Events
Before simulating coalescent and migration events for the inner tree, Lineage sampling times and transmission events must be fixed onto a coalescent timeline. This is deemed as the outer tree. There are three cases that we can allow for transmission events to be fixed:
1. User provides a host transmission tree
    * must be an ape::phylo object in Newick string format with node labels
2. User manually inputs a host transmission tree into YAML specification format under the Compartments header
    * each individually specified Compartment must include the name of the `source` of transmission and a `branching.time` for when the transmission occurred
3. No host tree is provided, and transmission events need to be generated

All 3 cases will result in generating an [EventLogger](EventLogger) object to record all the fixed events.

## Case 3: Generating Transmission Events
### Sampled infected hosts/cells


### Not-yet-sampled infected hosts/cells


### Unsampled infected hosts/cells
Unsampled infected hosts/cells (*U*) are individuals that do not contain any sampled Lineages, but may still contribute to transmission events in a transmission tree either as the recipient or the source of an infection. The number of *U* for each Compartment Type (*I'*) decreases as we go back in time as these unsampled infections transition into susceptible (*s*) individuals. 

The resolution of *U* Compartments earlier in coalescent time than the sampled infected (*i*) Compartment containing the most recently sampled Lineage is excluded from the simulation because they do not hold any sampled lineages that are being tracked. These *U* Compartments are not part of the *I'* inputted by the user. In the current implementation, *U* Compartments are able to be recipients in a transmission event, but only after first being a source to an *I* Compartment. 

Similarly, the resolution of *U* Compartments later in coalescent time than the transmission event involving the final *i* Compartment provides no information, so these *U* Compartments are excluded from the transmission tree. 

### Uninfected hosts/cells
Uninfected hosts/cells are susceptible (*s*) individuals. The number of *s* for each Compartment Type (*S*) increases as we follow the transmission tree back in time. 