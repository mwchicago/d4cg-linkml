

# Slot: condition_status 



URI: [ncit:C17726](http://purl.obolibrary.org/obo/NCIT_C17726)
Alias: condition_status

<!-- no inheritance hierarchy -->





## Applicable Classes

| Name | Description | Modifies Slot |
| --- | --- | --- |
| [FamilyMedicalHistory](FamilyMedicalHistory.md) |  |  no  |







## Properties

* Range: [ConditionStatusEnum](ConditionStatusEnum.md)

* Multivalued: True





## Comments

* 

## Identifier and Mapping Information





### Annotations

| property | value |
| --- | --- |
| sequence_group | 15002000 |




### Schema Source


* from schema: https://example.org/pcdc/schema




## Mappings

| Mapping Type | Mapped Value |
| ---  | ---  |
| self | ncit:C17726 |
| native | pcdc:condition_status |




## LinkML Source

<details>
```yaml
name: condition_status
extensions:
  provenance:
    tag: provenance
    value:
    - agent: mwatkins
      entity: pcdc.FamilyMedicalHistory.condition_status
      type: authored
      method: script
      description: Initializing PCDC Data Model LinkML schema.
      date: '20250808'
annotations:
  sequence_group:
    tag: sequence_group
    value: '15002000'
comments:
- ''
from_schema: https://example.org/pcdc/schema
rank: 1000
slot_uri: ncit:C17726
alias: condition_status
domain_of:
- FamilyMedicalHistory
range: ConditionStatusEnum
required: false
multivalued: true

```
</details>