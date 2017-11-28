A [CompartmentType](CompartmentType) is an object representing a category of Compartment objects that share a common set of rate parameters.  For example, a basic [susceptible-infected compartmental epidemic model](https://en.wikipedia.org/wiki/Compartmental_models_in_epidemiology) can be implemented with a single CompartmentType representing all sampled infected individuals and their respective source individuals, where we assume uniform transmission rates across hosts.  

## YAML syntax
```yaml
CompartmentTypes:
  <label>:
    transmission.rates: ()
    migration.rates: ()
    coalescent.rate: <value|R expression>
    bottleneck.size: <value|R expression>
```

