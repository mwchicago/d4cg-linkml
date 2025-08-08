

# Slot: age_at_censor_status 



URI: []()
Alias: age_at_censor_status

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
| sequence_group | 11009000 |




### Schema Source


* from schema: https://example.org/pcdc/schema




## Mappings

| Mapping Type | Mapped Value |
| ---  | ---  |
| self |  |
| native | pcdc:age_at_censor_status |




## LinkML Source

<details>
```yaml
name: age_at_censor_status
extensions:
  provenance:
    tag: provenance
    value:
    - agent: mwatkins
      entity: pcdc.StudySubject.age_at_censor_status
      type: authored
      method: script
      description: Initializing PCDC Data Model LinkML schema.
      date: '20250808'
annotations:
  sequence_group:
    tag: sequence_group
    value: '11009000'
comments:
- ''
from_schema: https://example.org/pcdc/schema
rank: 1000
slot_uri: ''
alias: age_at_censor_status
domain_of:
- StudySubject
range: integer
required: false
multivalued: true

```
</details>