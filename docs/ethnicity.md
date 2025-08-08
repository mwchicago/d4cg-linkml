

# Slot: ethnicity 



URI: [ncit:C16564](http://purl.obolibrary.org/obo/NCIT_C16564)
Alias: ethnicity

<!-- no inheritance hierarchy -->





## Applicable Classes

| Name | Description | Modifies Slot |
| --- | --- | --- |
| [StudySubject](StudySubject.md) |  |  no  |







## Properties

* Range: [EthnicityEnum](EthnicityEnum.md)

* Multivalued: True





## Comments

* 

## Identifier and Mapping Information





### Annotations

| property | value |
| --- | --- |
| sequence_group | 11013000 |




### Schema Source


* from schema: https://example.org/pcdc/schema




## Mappings

| Mapping Type | Mapped Value |
| ---  | ---  |
| self | ncit:C16564 |
| native | pcdc:ethnicity |




## LinkML Source

<details>
```yaml
name: ethnicity
extensions:
  provenance:
    tag: provenance
    value:
    - agent: mwatkins
      entity: pcdc.StudySubject.ethnicity
      type: authored
      method: script
      description: Initializing PCDC Data Model LinkML schema.
      date: '20250808'
annotations:
  sequence_group:
    tag: sequence_group
    value: '11013000'
comments:
- ''
from_schema: https://example.org/pcdc/schema
rank: 1000
slot_uri: ncit:C16564
alias: ethnicity
domain_of:
- StudySubject
range: EthnicityEnum
required: false
multivalued: true

```
</details>