

# Slot: nodal_pathology 



URI: []()
Alias: nodal_pathology

<!-- no inheritance hierarchy -->





## Applicable Classes

| Name | Description | Modifies Slot |
| --- | --- | --- |
| [DiseaseSiteAssessment](DiseaseSiteAssessment.md) |  |  no  |







## Properties

* Range: [NodalPathologyEnum](NodalPathologyEnum.md)

* Multivalued: True





## Comments

* 

## Identifier and Mapping Information





### Annotations

| property | value |
| --- | --- |
| sequence_group | 24033000 |




### Schema Source


* from schema: https://example.org/pcdc/schema




## Mappings

| Mapping Type | Mapped Value |
| ---  | ---  |
| self |  |
| native | pcdc:nodal_pathology |




## LinkML Source

<details>
```yaml
name: nodal_pathology
extensions:
  provenance:
    tag: provenance
    value:
    - agent: mwatkins
      entity: pcdc.DiseaseSiteAssessment.nodal_pathology
      type: authored
      method: script
      description: Initializing PCDC Data Model LinkML schema.
      date: '20250808'
annotations:
  sequence_group:
    tag: sequence_group
    value: '24033000'
comments:
- ''
from_schema: https://example.org/pcdc/schema
rank: 1000
slot_uri: ''
alias: nodal_pathology
domain_of:
- DiseaseSiteAssessment
range: NodalPathologyEnum
required: false
multivalued: true

```
</details>