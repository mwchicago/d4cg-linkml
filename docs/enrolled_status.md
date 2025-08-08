

# Slot: enrolled_status 



URI: [ncit:C168928](http://purl.obolibrary.org/obo/NCIT_C168928)
Alias: enrolled_status

<!-- no inheritance hierarchy -->





## Applicable Classes

| Name | Description | Modifies Slot |
| --- | --- | --- |
| [StudySubject](StudySubject.md) |  |  no  |







## Properties

* Range: [EnrolledStatusEnum](EnrolledStatusEnum.md)

* Multivalued: True





## Comments

* 

## Identifier and Mapping Information





### Annotations

| property | value |
| --- | --- |
| sequence_group | 11005000 |




### Schema Source


* from schema: https://example.org/pcdc/schema




## Mappings

| Mapping Type | Mapped Value |
| ---  | ---  |
| self | ncit:C168928 |
| native | pcdc:enrolled_status |




## LinkML Source

<details>
```yaml
name: enrolled_status
extensions:
  provenance:
    tag: provenance
    value:
    - agent: mwatkins
      entity: pcdc.StudySubject.enrolled_status
      type: authored
      method: script
      description: Initializing PCDC Data Model LinkML schema.
      date: '20250808'
annotations:
  sequence_group:
    tag: sequence_group
    value: '11005000'
comments:
- ''
from_schema: https://example.org/pcdc/schema
rank: 1000
slot_uri: ncit:C168928
alias: enrolled_status
domain_of:
- StudySubject
range: EnrolledStatusEnum
required: false
multivalued: true

```
</details>