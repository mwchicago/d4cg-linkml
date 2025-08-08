

# Slot: efs_censor_status 



URI: []()
Alias: efs_censor_status

<!-- no inheritance hierarchy -->





## Applicable Classes

| Name | Description | Modifies Slot |
| --- | --- | --- |
| [StudySubject](StudySubject.md) |  |  no  |







## Properties

* Range: [EfsCensorStatusEnum](EfsCensorStatusEnum.md)

* Multivalued: True





## Comments

* 

## Identifier and Mapping Information





### Annotations

| property | value |
| --- | --- |
| sequence_group | 11010000 |




### Schema Source


* from schema: https://example.org/pcdc/schema




## Mappings

| Mapping Type | Mapped Value |
| ---  | ---  |
| self |  |
| native | pcdc:efs_censor_status |




## LinkML Source

<details>
```yaml
name: efs_censor_status
extensions:
  provenance:
    tag: provenance
    value:
    - agent: mwatkins
      entity: pcdc.StudySubject.efs_censor_status
      type: authored
      method: script
      description: Initializing PCDC Data Model LinkML schema.
      date: '20250808'
annotations:
  sequence_group:
    tag: sequence_group
    value: '11010000'
comments:
- ''
from_schema: https://example.org/pcdc/schema
rank: 1000
slot_uri: ''
alias: efs_censor_status
domain_of:
- StudySubject
range: EfsCensorStatusEnum
required: false
multivalued: true

```
</details>