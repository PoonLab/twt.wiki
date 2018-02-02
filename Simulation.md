## Summary

Simulation for **treeswithintrees** (*twt*) occurs in two stages unless the user provides a transmission (host) tree as an input.  The first stage generates the transmission (outer) tree, and the second stage generates the pathogen (inner) tree given the outer tree.

First, *twt* simulates the transmission (outer) tree given the numbers of sampled and unsampled infected hosts and uninfected hosts.  Accounting for the unsampled and uninfected hosts is necessary to determine the rate that sampled infections converge to transmission events going back in time.  Note that the transmission tree may contain singleton nodes where a branch of the transmission history switches from a sampled host to an unsampled source host.

Second, *twt* fixes the transmission tree and simulates the pathogen tree within it, with user-specified rates of migration and coalescence and transmission bottleneck sizes.  Note that since we have fixed the transmission tree, it is no longer necessary to track unsampled and uninfected hosts.  

In general, simulations proceed back in time and consist of *fixed* and *random* events.  The timing of random events are determined by the rate parameters associated with each potential event, and we assume exponential waiting times (constant rates) to the next random event.  Fixed events are predetermined and override random events -- in other words, if the waiting time to any random event is further back in time than the next fixed event, then we resolve that fixed event and restart the simulation from that time point.


## Simulating the outer tree

The fixed events for simulating the outer tree are the sampling times of the sampled hosts.  There must be, by definition, at least one sampled host at the initial time `t=0`.

The random events are the convergence of hosts back in time to transmission events.  These may involve the transmission from either a sampled or an unsampled host to an uninfected (susceptible) host.  As a result, every transmission increments the number of uninfected hosts by one.  The overall rate that a sampled host coalesces with another host is proportional to:
* the intrinsic transmission rate of the CompartmentType of the source (beta).  
* the number of sampled or unsampled infected individuals of the CompartmentType of the source
* the number of uninfected individuals of the CompartmentType of the recipient
These are all parameters that have to be specified by the user.

For now, we assume that the total population size of hosts (*N*) is constant over time.  Suppose there is only one CompartmentType.  At time `0` (the present), the number of sampled infected hosts be *I*, unsampled infected hosts be *I'*, and uninfected hosts be *S*.  *N=I+I'+S* for all times `t`.  Let's say we've sampled two infected hosts at `t=0` (*I=2*) and that there are a total of *N=100* individuals in the population.  

In future work, we are going to allow pathogen lineages to vary in transmission rates through the LineageType object, which will introduce a fourth term into calculating the net transmission rate between source and recipient CompartmentTypes.


## Simulating the inner tree

At this stage, we have fixed the outer tree.  The fixed events for simulating the inner tree are the sampling times of pathogen lineages within the sampled hosts, and the transmission events.  The sampling of a host is defined by the sampling of at least one lineage within that host.  There may be more than one pathogen lineage sampled from a host, and they may be sampled at different points in time.  In other words, the earlier sampling of a lineage is a fixed event that eventually occurs as we follow a sampled host back in time.  For all sampled lineages, we track those that have been sampled at time `t` and those that have yet to be sampled as separate lists.

The random events for simulating the inner tree are: 
* The coalescence of two Lineages in the same host.  Lineages in different hosts cannot coalesce.  The Lineages that coalesce are no longer active (i.e., "not extant") --- they cannot coalesce with other Lineages, migrate to another host, or be involved in a transmission bottleneck.  Instead, they are both replaced by one ancestral Lineage that assumes an "extant" status.  This ancestral lineage is also considered to be "sampled", even though it has not been directly observed. 
* The migration of a Lineage to another host.  Migrations occur at an intrinsic rate that is defined by the source and destination CompartmentTypes and is set by the user, and is proportional to the pathogen population size in the source Compartment.  For now, we have to make the simplifying assumption that this population size is the same as that determines the coalescence rate (i.e., the effective population size).  
* The transmission bottleneck.  We assume that the bottleneck is a random sample of the Lineages that have not yet coalesced by the time we reach the transmission event for that host.  It is more complicated than this because the bottleneck is determining how many viruses are transmitted from the source to the recipient host going forward in time, whereas we are tracking the provenance of sampled Lineages.  


## Inputs

| Input | Class | Value | Required | 
|-------|-------|-------|----------|
| Sample times | Lineage | Numeric | Yes |
| Sample locations | Lineage | Compartment | Yes |
| Number of unsampled lineages | CompartmentType | Numeric | No? |
| Number of uninfected members | CompartmentType | Numeric | No? |


## Summary

The simulation comprises *fixed* and *random* events.  Initially, the fixed events are the sampling times and locations of pathogen lineages, which must be provided by the user.  If the user does not supply a transmission tree, then the tree needs to be generated by sampling [transmission](Transmission) events.  Rates of transmission between compartments of different types is determined by the total numbers of susceptible and (sampled/unsampled) infected members of the respective types, and the per-contact rate.  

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
