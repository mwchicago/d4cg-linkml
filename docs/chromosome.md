

# Slot: chromosome 



URI: [ncit:C13202](http://purl.obolibrary.org/obo/NCIT_C13202)
Alias: chromosome

<!-- no inheritance hierarchy -->





## Applicable Classes

| Name | Description | Modifies Slot |
| --- | --- | --- |
| [GeneticAnalysis](GeneticAnalysis.md) |  |  no  |







## Properties

* Range: [ChromosomeEnum](ChromosomeEnum.md)

* Multivalued: True





## Comments

* 

## Identifier and Mapping Information





### Annotations

| property | value |
| --- | --- |
| sequence_group | 18016000 |




### Schema Source


* from schema: https://example.org/pcdc/schema




## Mappings

| Mapping Type | Mapped Value |
| ---  | ---  |
| self | ncit:C13202 |
| native | pcdc:chromosome |




## LinkML Source

<details>
```yaml
name: chromosome
extensions:
  provenance:
    tag: provenance
    value:
    - agent: mwatkins
      entity: pcdc.GeneticAnalysis.chromosome
      type: authored
      method: script
      description: Initializing PCDC Data Model LinkML schema.
      date: '20250808'
annotations:
  sequence_group:
    tag: sequence_group
    value: '18016000'
comments:
- ''
from_schema: https://example.org/pcdc/schema
rank: 1000
slot_uri: ncit:C13202
alias: chromosome
domain_of:
- GeneticAnalysis
range: ChromosomeEnum
required: false
multivalued: true

```
</details>