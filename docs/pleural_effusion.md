

# Slot: pleural_effusion 



URI: [ncit:C3331](http://purl.obolibrary.org/obo/NCIT_C3331)
Alias: pleural_effusion

<!-- no inheritance hierarchy -->





## Applicable Classes

| Name | Description | Modifies Slot |
| --- | --- | --- |
| [DiseaseSiteAssessment](DiseaseSiteAssessment.md) |  |  no  |







## Properties

* Range: [PleuralEffusionEnum](PleuralEffusionEnum.md)

* Multivalued: True





## Comments

* 

## Identifier and Mapping Information





### Annotations

| property | value |
| --- | --- |
| sequence_group | 24025000 |




### Schema Source


* from schema: https://example.org/pcdc/schema




## Mappings

| Mapping Type | Mapped Value |
| ---  | ---  |
| self | ncit:C3331 |
| native | pcdc:pleural_effusion |




## LinkML Source

<details>
```yaml
name: pleural_effusion
extensions:
  provenance:
    tag: provenance
    value:
    - agent: mwatkins
      entity: pcdc.DiseaseSiteAssessment.pleural_effusion
      type: authored
      method: script
      description: Initializing PCDC Data Model LinkML schema.
      date: '20250808'
annotations:
  sequence_group:
    tag: sequence_group
    value: '24025000'
comments:
- ''
from_schema: https://example.org/pcdc/schema
rank: 1000
slot_uri: ncit:C3331
alias: pleural_effusion
domain_of:
- DiseaseSiteAssessment
range: PleuralEffusionEnum
required: false
multivalued: true

```
</details>