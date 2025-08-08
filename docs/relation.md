

# Slot: relation 



URI: [ncit:C21480](http://purl.obolibrary.org/obo/NCIT_C21480)
Alias: relation

<!-- no inheritance hierarchy -->





## Applicable Classes

| Name | Description | Modifies Slot |
| --- | --- | --- |
| [FamilyMedicalHistory](FamilyMedicalHistory.md) |  |  no  |







## Properties

* Range: [RelationEnum](RelationEnum.md)

* Multivalued: True





## Comments

* 

## Identifier and Mapping Information





### Annotations

| property | value |
| --- | --- |
| sequence_group | 15004000 |




### Schema Source


* from schema: https://example.org/pcdc/schema




## Mappings

| Mapping Type | Mapped Value |
| ---  | ---  |
| self | ncit:C21480 |
| native | pcdc:relation |




## LinkML Source

<details>
```yaml
name: relation
extensions:
  provenance:
    tag: provenance
    value:
    - agent: mwatkins
      entity: pcdc.FamilyMedicalHistory.relation
      type: authored
      method: script
      description: Initializing PCDC Data Model LinkML schema.
      date: '20250808'
annotations:
  sequence_group:
    tag: sequence_group
    value: '15004000'
comments:
- ''
from_schema: https://example.org/pcdc/schema
rank: 1000
slot_uri: ncit:C21480
alias: relation
domain_of:
- FamilyMedicalHistory
range: RelationEnum
required: false
multivalued: true

```
</details>