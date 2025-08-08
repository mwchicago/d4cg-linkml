

# Slot: disease_group 



URI: []()
Alias: disease_group

<!-- no inheritance hierarchy -->





## Applicable Classes

| Name | Description | Modifies Slot |
| --- | --- | --- |
| [StudySubject](StudySubject.md) |  |  no  |







## Properties

* Range: [DiseaseGroupEnum](DiseaseGroupEnum.md)

* Multivalued: True





## Comments

* 

## Identifier and Mapping Information





### Annotations

| property | value |
| --- | --- |
| sequence_group | 11003000 |




### Schema Source


* from schema: https://example.org/pcdc/schema




## Mappings

| Mapping Type | Mapped Value |
| ---  | ---  |
| self |  |
| native | pcdc:disease_group |




## LinkML Source

<details>
```yaml
name: disease_group
extensions:
  provenance:
    tag: provenance
    value:
    - agent: mwatkins
      entity: pcdc.StudySubject.disease_group
      type: authored
      method: script
      description: Initializing PCDC Data Model LinkML schema.
      date: '20250808'
annotations:
  sequence_group:
    tag: sequence_group
    value: '11003000'
comments:
- ''
from_schema: https://example.org/pcdc/schema
rank: 1000
slot_uri: ''
alias: disease_group
domain_of:
- StudySubject
range: DiseaseGroupEnum
required: false
multivalued: true

```
</details>