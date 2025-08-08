

# Slot: treatment_arm 



URI: [ncit:C15538](http://purl.obolibrary.org/obo/NCIT_C15538)
Alias: treatment_arm

<!-- no inheritance hierarchy -->





## Applicable Classes

| Name | Description | Modifies Slot |
| --- | --- | --- |
| [StudySubject](StudySubject.md) |  |  no  |







## Properties

* Range: [TreatmentArmEnum](TreatmentArmEnum.md)

* Multivalued: True





## Comments

* 

## Identifier and Mapping Information





### Annotations

| property | value |
| --- | --- |
| sequence_group | 11007000 |




### Schema Source


* from schema: https://example.org/pcdc/schema




## Mappings

| Mapping Type | Mapped Value |
| ---  | ---  |
| self | ncit:C15538 |
| native | pcdc:treatment_arm |




## LinkML Source

<details>
```yaml
name: treatment_arm
extensions:
  provenance:
    tag: provenance
    value:
    - agent: mwatkins
      entity: pcdc.StudySubject.treatment_arm
      type: authored
      method: script
      description: Initializing PCDC Data Model LinkML schema.
      date: '20250808'
annotations:
  sequence_group:
    tag: sequence_group
    value: '11007000'
comments:
- ''
from_schema: https://example.org/pcdc/schema
rank: 1000
slot_uri: ncit:C15538
alias: treatment_arm
domain_of:
- StudySubject
range: TreatmentArmEnum
required: false
multivalued: true

```
</details>