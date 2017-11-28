A [Compartment](Compartment) is an object representing an individual host environment that may contain one or more pathogen lineages.  

## YAML template
```yaml
Compartments:
  <unique string identifier>:
    type: <reference to CompartmentType object>
    source: <reference to another Compartment object>
    inf.time: <"birth" time of this Compartment from transmission>
    pop.size: <propagate to replicate Compartment objects>
```
