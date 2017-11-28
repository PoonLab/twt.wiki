## Overview

A simulation is configured with a [YAML](http://yaml.org/) specification file.  If there is no input tree, then a host tree is simulated from this configuration before the simulation of lineage coalescence.  If an input tree is provided by the user, then the program will skip directly to the lineage simulation stage.  The YAML file can comprise of the following components:

### Compartment Type

A compartment represents a host individual that can carry one or more pathogen lineages.  A CompartmentType is a class of compartments that is defined by specific rate parameter values, such as a [coalescence rate](Coalescence).  In a strict sense, it is a convenience class for replicating parameter values across a number of Compartment objects.  

### Compartment

A [Compartment](Compartment) is an individual instance of a [CompartmentType](CompartmentType).  A [Lineage](Lineage) object representing an individual pathogen is contained within one and only one [Compartment](Compartment) at any time during the simulation, although it may switch to another Compartment due to [transmission](Transmission) or [migration](Migration).

### Lineage Type

A [LineageType](LineageType) is a class of lineages that are defined by specific rate parameter values.  **This is going to be an experimental class.**  This would allow sets of lineages to have a greater or lesser probability of being passed through a transmission bottleneck, or skew the probability of being coalesced to the next common ancestor (selection within hosts).

### Lineage 

A [Lineage](Lineage) represents an individual pathogen lineage that may be [transmitted](Transmission) or [migrate](Migration) between different [Compartments](Compartment).  A lineage has a [sampling time](SamplingTime) that is measured in reverse time relative to the most recent lineage sample.

## Examples

Basic within-host coalescent:
```yaml
CompartmentType:
  'host':
    transmission.rates: ()
    migration.rates: ()
    coalescent.rate: 0.01  # per lineage pair (reciprocal of effective population size)
    bottleneck.size: undefined  # not relevant
Compartments:
  'A':
    type: host
    source: undefined
    inf.time: undefined
    sampling.time: 0.0
    pop.size: 1
Lineages:
  '1':
    type: undefined
    sampling.time: 0.0
    host: A
    pop.size: 100
```
