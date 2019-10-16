## Overview

A simulation is configured with a [YAML](http://yaml.org/) specification file.  If there is no input tree, then a host tree is simulated from this configuration before the simulation of lineage coalescence.  If an input tree is provided by the user, then the program will skip directly to the lineage simulation stage.  The YAML file can comprise of the following components:

### Origin Times

The origin times field of the YAML file is where we specify the starting conditions and time scale of the simulation.  We specify parameters under the following hierarchy:
* `LineageType`
  * `start` - the number of simulation time units between the origin of this LineageType and the most recent sample (zero in reverse time).
  * `susceptibles` - the number of susceptible individuals per CompartmentType at time `start`

Example:
```yaml
OriginTimes:
  'virus':
    start: 10.0  # duration of simulation
    susceptibles:
      - host1: 49
      - host2: 50
```

### Compartment Type

A compartment represents a host individual that can carry one or more pathogen lineages.  A CompartmentType is a class of compartments that is defined by specific rate parameter values, such as a [coalescence rate](Coalescence).  In a strict sense, it is a convenience class for replicating parameter values across a number of Compartment objects.  

* `name` - a unique label for the CompartmentType
  * `branching.rates` - in reverse time, these are the rates that a Lineage moves from a recipient Compartment (where a new infection was established) of any other Type to a source Compartment of this Type.  Specified as an expression that can be appended to the R command `list`.
  * `migration.rates` - in reverse time, these are the rates that a Lineage moves from a recipient Compartment (already infected) of any other Type to a source Compartment of this Type.  Specified as an expression that can be appended to the R command `list`.
  * `bottleneck.size` - a positive integer value that indicates the maximum number of Lineages that can be transmitted from a source to recipient Compartment.  In reverse (coalescent) time, this limits the number of Lineages that can be followed into the source Compartment.
  * `coalescent.rate` - the rate that Lineages in the same Compartment of this Type coalesce to a common ancestor
  * `wait.time.distr` - a probability distribution of waiting times between the infection time and first sampling time for a Compartment of this Type.
     * `dist` - when prefixed with `d`, specifies a R function for the density of a probability distribution function, *e.g.*, `dexp`.
     * `hyperparameters`
        * a named list of hyperparameter values
  * `popn.growth.dynamics` - a piecewise linear model of Lineage population size within a Compartment of this Type, parameterized in forward time (from time of infection).
     * `piece1` - an arbitrary label for the first linear piece
        * `startTime` - lower time bound of this piece
        * `startPopn` - population size at lower (less recent) time
        * `endTime` - upper time bound of this piece
        * `endPopn` - population size at upper (more recent) time
        * `slope` - alternate parameterization, change in population size per unit time
        * `intercept` - alternate parameterization, population size at time zero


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
    effective.size: 10  # 0.1 coalescence rate per lineage pair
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
