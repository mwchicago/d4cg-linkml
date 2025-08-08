

# Slot: method 



URI: [ncit:C83312](http://purl.obolibrary.org/obo/NCIT_C83312)
Alias: method

<!-- no inheritance hierarchy -->





## Applicable Classes

| Name | Description | Modifies Slot |
| --- | --- | --- |
| [GeneticAnalysis](GeneticAnalysis.md) |  |  no  |
| [LaboratoryTest](LaboratoryTest.md) |  |  no  |
| [MinimalResidualDisease](MinimalResidualDisease.md) |  |  no  |







## Properties

* Range: [MethodEnum](MethodEnum.md)

* Multivalued: True





## Comments

* 

## Identifier and Mapping Information





### Annotations

| property | value |
| --- | --- |
| sequence_group | 17007000 |




### Schema Source


* from schema: https://example.org/pcdc/schema




## Mappings

| Mapping Type | Mapped Value |
| ---  | ---  |
| self | ncit:C83312 |
| native | pcdc:method |




## LinkML Source

<details>
```yaml
name: method
extensions:
  provenance:
    tag: provenance
    value:
    - agent: mwatkins
      entity: pcdc.LaboratoryTest.method
      type: authored
      method: script
      description: Initializing PCDC Data Model LinkML schema.
      date: '20250808'
annotations:
  sequence_group:
    tag: sequence_group
    value: '17007000'
comments:
- ''
from_schema: https://example.org/pcdc/schema
rank: 1000
slot_uri: ncit:C83312
alias: method
domain_of:
- LaboratoryTest
- GeneticAnalysis
- MinimalResidualDisease
range: MethodEnum
required: false
multivalued: true

```
</details>