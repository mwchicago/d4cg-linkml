

# Slot: cause_of_death_detail 



URI: [ncit:C168868](http://purl.obolibrary.org/obo/NCIT_C168868)
Alias: cause_of_death_detail

<!-- no inheritance hierarchy -->





## Applicable Classes

| Name | Description | Modifies Slot |
| --- | --- | --- |
| [SurvivalCharacteristics](SurvivalCharacteristics.md) |  |  no  |







## Properties

* Range: [CauseOfDeathDetailEnum](CauseOfDeathDetailEnum.md)

* Multivalued: True





## Comments

* 

## Identifier and Mapping Information





### Annotations

| property | value |
| --- | --- |
| sequence_group | 14009000 |




### Schema Source


* from schema: https://example.org/pcdc/schema




## Mappings

| Mapping Type | Mapped Value |
| ---  | ---  |
| self | ncit:C168868 |
| native | pcdc:cause_of_death_detail |




## LinkML Source

<details>
```yaml
name: cause_of_death_detail
extensions:
  provenance:
    tag: provenance
    value:
    - agent: mwatkins
      entity: pcdc.SurvivalCharacteristics.cause_of_death_detail
      type: authored
      method: script
      description: Initializing PCDC Data Model LinkML schema.
      date: '20250808'
annotations:
  sequence_group:
    tag: sequence_group
    value: '14009000'
comments:
- ''
from_schema: https://example.org/pcdc/schema
rank: 1000
slot_uri: ncit:C168868
alias: cause_of_death_detail
domain_of:
- SurvivalCharacteristics
range: CauseOfDeathDetailEnum
required: false
multivalued: true

```
</details>