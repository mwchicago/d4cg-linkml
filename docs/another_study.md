

# Slot: another_study 



URI: [ncit:C178073](http://purl.obolibrary.org/obo/NCIT_C178073)
Alias: another_study

<!-- no inheritance hierarchy -->





## Applicable Classes

| Name | Description | Modifies Slot |
| --- | --- | --- |
| [OffProtocolTherapyOrStudy](OffProtocolTherapyOrStudy.md) |  |  no  |







## Properties

* Range: [AnotherStudyEnum](AnotherStudyEnum.md)

* Multivalued: True





## Comments

* 

## Identifier and Mapping Information





### Annotations

| property | value |
| --- | --- |
| sequence_group | 13006000 |




### Schema Source


* from schema: https://example.org/pcdc/schema




## Mappings

| Mapping Type | Mapped Value |
| ---  | ---  |
| self | ncit:C178073 |
| native | pcdc:another_study |




## LinkML Source

<details>
```yaml
name: another_study
extensions:
  provenance:
    tag: provenance
    value:
    - agent: mwatkins
      entity: pcdc.OffProtocolTherapyOrStudy.another_study
      type: authored
      method: script
      description: Initializing PCDC Data Model LinkML schema.
      date: '20250808'
annotations:
  sequence_group:
    tag: sequence_group
    value: '13006000'
comments:
- ''
from_schema: https://example.org/pcdc/schema
rank: 1000
slot_uri: ncit:C178073
alias: another_study
domain_of:
- OffProtocolTherapyOrStudy
range: AnotherStudyEnum
required: false
multivalued: true

```
</details>