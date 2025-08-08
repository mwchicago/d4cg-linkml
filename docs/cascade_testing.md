

# Slot: cascade_testing 



URI: [ncit:C200724](http://purl.obolibrary.org/obo/NCIT_C200724)
Alias: cascade_testing

<!-- no inheritance hierarchy -->





## Applicable Classes

| Name | Description | Modifies Slot |
| --- | --- | --- |
| [GeneticAnalysis](GeneticAnalysis.md) |  |  no  |







## Properties

* Range: [CascadeTestingEnum](CascadeTestingEnum.md)

* Multivalued: True





## Comments

* 

## Identifier and Mapping Information





### Annotations

| property | value |
| --- | --- |
| sequence_group | 18009000 |




### Schema Source


* from schema: https://example.org/pcdc/schema




## Mappings

| Mapping Type | Mapped Value |
| ---  | ---  |
| self | ncit:C200724 |
| native | pcdc:cascade_testing |




## LinkML Source

<details>
```yaml
name: cascade_testing
extensions:
  provenance:
    tag: provenance
    value:
    - agent: mwatkins
      entity: pcdc.GeneticAnalysis.cascade_testing
      type: authored
      method: script
      description: Initializing PCDC Data Model LinkML schema.
      date: '20250808'
annotations:
  sequence_group:
    tag: sequence_group
    value: '18009000'
comments:
- ''
from_schema: https://example.org/pcdc/schema
rank: 1000
slot_uri: ncit:C200724
alias: cascade_testing
domain_of:
- GeneticAnalysis
range: CascadeTestingEnum
required: false
multivalued: true

```
</details>