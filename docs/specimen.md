

# Slot: specimen 



URI: [ncit:C70713](http://purl.obolibrary.org/obo/NCIT_C70713)
Alias: specimen

<!-- no inheritance hierarchy -->





## Applicable Classes

| Name | Description | Modifies Slot |
| --- | --- | --- |
| [Immunohistochemistry](Immunohistochemistry.md) |  |  no  |
| [GeneticAnalysis](GeneticAnalysis.md) |  |  no  |
| [LaboratoryTest](LaboratoryTest.md) |  |  no  |
| [MinimalResidualDisease](MinimalResidualDisease.md) |  |  no  |







## Properties

* Range: [SpecimenEnum](SpecimenEnum.md)

* Multivalued: True





## Comments

* 

## Identifier and Mapping Information





### Annotations

| property | value |
| --- | --- |
| sequence_group | 17006000 |




### Schema Source


* from schema: https://example.org/pcdc/schema




## Mappings

| Mapping Type | Mapped Value |
| ---  | ---  |
| self | ncit:C70713 |
| native | pcdc:specimen |




## LinkML Source

<details>
```yaml
name: specimen
extensions:
  provenance:
    tag: provenance
    value:
    - agent: mwatkins
      entity: pcdc.LaboratoryTest.specimen
      type: authored
      method: script
      description: Initializing PCDC Data Model LinkML schema.
      date: '20250808'
annotations:
  sequence_group:
    tag: sequence_group
    value: '17006000'
comments:
- ''
from_schema: https://example.org/pcdc/schema
rank: 1000
slot_uri: ncit:C70713
alias: specimen
domain_of:
- LaboratoryTest
- GeneticAnalysis
- Immunohistochemistry
- MinimalResidualDisease
range: SpecimenEnum
required: false
multivalued: true

```
</details>