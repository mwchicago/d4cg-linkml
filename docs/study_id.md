

# Slot: study_id 



URI: [ncit:C83082](http://purl.obolibrary.org/obo/NCIT_C83082)
Alias: study_id

<!-- no inheritance hierarchy -->





## Applicable Classes

| Name | Description | Modifies Slot |
| --- | --- | --- |
| [StudySubject](StudySubject.md) |  |  no  |







## Properties

* Range: [StudyIdEnum](StudyIdEnum.md)

* Multivalued: True





## Comments

* 

## Identifier and Mapping Information





### Annotations

| property | value |
| --- | --- |
| sequence_group | 11006000 |




### Schema Source


* from schema: https://example.org/pcdc/schema




## Mappings

| Mapping Type | Mapped Value |
| ---  | ---  |
| self | ncit:C83082 |
| native | pcdc:study_id |




## LinkML Source

<details>
```yaml
name: study_id
extensions:
  provenance:
    tag: provenance
    value:
    - agent: mwatkins
      entity: pcdc.StudySubject.study_id
      type: authored
      method: script
      description: Initializing PCDC Data Model LinkML schema.
      date: '20250808'
annotations:
  sequence_group:
    tag: sequence_group
    value: '11006000'
comments:
- ''
from_schema: https://example.org/pcdc/schema
rank: 1000
slot_uri: ncit:C83082
alias: study_id
domain_of:
- StudySubject
range: StudyIdEnum
required: false
multivalued: true

```
</details>