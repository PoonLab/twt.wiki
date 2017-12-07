A [CompartmentType](CompartmentType) is an object representing a category of Compartment objects that share a common set of rate parameters.  For example, a basic [susceptible-infected compartmental epidemic model](https://en.wikipedia.org/wiki/Compartmental_models_in_epidemiology) can be implemented with a single CompartmentType representing all sampled infected individuals and their respective source individuals, where we assume uniform transmission rates across hosts.  

## YAML syntax
```yaml
CompartmentTypes:
  <label>:
    transmission.rates: {<CompartmentType>: <rate>, ...}
    migration.rates: {<CompartmentType>: <rate>, ...}
    coalescent.rate: <value|R expression>
    bottleneck.size: <value|R expression>
```

## Description
* `label` is a unique string identifier that is used to associate individual [Compartment](Compartment) objects as instances of this CompartmentType.
* `transmission.rates` is a dictionary of [transmission](Transmission) rates from specific CompartmentTypes.  We assume that transmission rates are uniform over all instance of a specific CompartmentType.
* `migration.rates` is a dictionary of [migration](Migration) rates from specific CompartmentTypes.  
* `coalescent.rate` determines the rate that [lineages](Lineages) coalesce to common ancestors within a Compartment of this type.  If this is set to a numerical value, then we assume a constant rate of coalesce (effective population size) over time for an instance of the CompartmentType until it reaches the transmission event.  If this is set to an R expression, then the expression must resolve to a univariate function of time `t`, where `t` is measured forward relative to the infection time (which is different from the way we usually deal with time for coalescent simulation).  For example, `1/(10 + 0.1*t)` would evaluate to a reciprocal decay function controlled by the linear growth of effective population size over time.
* 