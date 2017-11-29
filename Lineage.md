A [Lineage](Lineage) is an object representing an individual pathogen lineage. 

## YAML template
```yaml
Lineages:
  <label>:
    type: <reference to LineageType object>
    sampling.time: <sampling time of pathogen>
    host: <reference to Compartment object at sampling time>
```

## Arguments
* `label` is a unique string identifier that is used to map a Lineage object to a leaf/node label of a user-specified input tree.
* `type` identifies the [LineageType](LineageType) that this Lineage object is an instance of.
* `sampling.time` records the time at which the pathogen was sampled.
* `host` records the source from where the pathogen was sampled from, and is a reference to a Compartment object.  The `host` will change as the Lineage object is traced back in time. 


## Details


## Examples
