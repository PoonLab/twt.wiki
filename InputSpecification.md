# Input specification

A simulation is configured with a [YAML](http://yaml.org/) specification file.  If there is no input tree, then a host tree is simulated from this configuration before the simulation of lineage coalescence.  If an input tree is provided by the user, then the program will skip directly to the lineage simulation stage. 

## Compartment Types

A compartment represents a host individual that can carry one or more pathogen lineages.  A CompartmentType is a class of compartments that is defined by specific rate parameter values.  In a strict sense, it is a convenience class for replicating parameter values across a number of Compartment objects.  

## Compartment

A Compartment is an instance of a CompartmentType.  