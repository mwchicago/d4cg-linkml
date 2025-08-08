

# Slot: pericardial_effusion 



URI: [ncit:C3319](http://purl.obolibrary.org/obo/NCIT_C3319)
Alias: pericardial_effusion

<!-- no inheritance hierarchy -->





## Applicable Classes

| Name | Description | Modifies Slot |
| --- | --- | --- |
| [DiseaseSiteAssessment](DiseaseSiteAssessment.md) |  |  no  |







## Properties

* Range: [PericardialEffusionEnum](PericardialEffusionEnum.md)

* Multivalued: True





## Comments

* 

## Identifier and Mapping Information





### Annotations

| property | value |
| --- | --- |
| sequence_group | 24026000 |




### Schema Source


* from schema: https://example.org/pcdc/schema




## Mappings

| Mapping Type | Mapped Value |
| ---  | ---  |
| self | ncit:C3319 |
| native | pcdc:pericardial_effusion |




## LinkML Source

<details>
```yaml
name: pericardial_effusion
extensions:
  provenance:
    tag: provenance
    value:
    - agent: mwatkins
      entity: pcdc.DiseaseSiteAssessment.pericardial_effusion
      type: authored
      method: script
      description: Initializing PCDC Data Model LinkML schema.
      date: '20250808'
annotations:
  sequence_group:
    tag: sequence_group
    value: '24026000'
comments:
- ''
from_schema: https://example.org/pcdc/schema
rank: 1000
slot_uri: ncit:C3319
alias: pericardial_effusion
domain_of:
- DiseaseSiteAssessment
range: PericardialEffusionEnum
required: false
multivalued: true

```
</details>