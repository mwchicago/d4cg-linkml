

# Slot: year_at_enrollment 



URI: [ncit:C177353](http://purl.obolibrary.org/obo/NCIT_C177353)
Alias: year_at_enrollment

<!-- no inheritance hierarchy -->





## Applicable Classes

| Name | Description | Modifies Slot |
| --- | --- | --- |
| [StudySubject](StudySubject.md) |  |  no  |







## Properties

* Range: [Integer](Integer.md)

* Multivalued: True





## Comments

* 

## Identifier and Mapping Information





### Annotations

| property | value |
| --- | --- |
| sequence_group | 11008000 |




### Schema Source


* from schema: https://example.org/pcdc/schema




## Mappings

| Mapping Type | Mapped Value |
| ---  | ---  |
| self | ncit:C177353 |
| native | pcdc:year_at_enrollment |




## LinkML Source

<details>
```yaml
name: year_at_enrollment
extensions:
  provenance:
    tag: provenance
    value:
    - agent: mwatkins
      entity: pcdc.StudySubject.year_at_enrollment
      type: authored
      method: script
      description: Initializing PCDC Data Model LinkML schema.
      date: '20250808'
annotations:
  sequence_group:
    tag: sequence_group
    value: '11008000'
comments:
- ''
from_schema: https://example.org/pcdc/schema
rank: 1000
slot_uri: ncit:C177353
alias: year_at_enrollment
domain_of:
- StudySubject
range: integer
required: false
multivalued: true

```
</details>