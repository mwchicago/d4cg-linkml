

# Slot: age_lost_to_follow_up 



URI: [ncit:C172679](http://purl.obolibrary.org/obo/NCIT_C172679)
Alias: age_lost_to_follow_up

<!-- no inheritance hierarchy -->





## Applicable Classes

| Name | Description | Modifies Slot |
| --- | --- | --- |
| [SurvivalCharacteristics](SurvivalCharacteristics.md) |  |  no  |







## Properties

* Range: [Integer](Integer.md)

* Multivalued: True





## Comments

* 

## Identifier and Mapping Information





### Annotations

| property | value |
| --- | --- |
| sequence_group | 14005000 |




### Schema Source


* from schema: https://example.org/pcdc/schema




## Mappings

| Mapping Type | Mapped Value |
| ---  | ---  |
| self | ncit:C172679 |
| native | pcdc:age_lost_to_follow_up |




## LinkML Source

<details>
```yaml
name: age_lost_to_follow_up
extensions:
  provenance:
    tag: provenance
    value:
    - agent: mwatkins
      entity: pcdc.SurvivalCharacteristics.age_lost_to_follow_up
      type: authored
      method: script
      description: Initializing PCDC Data Model LinkML schema.
      date: '20250808'
annotations:
  sequence_group:
    tag: sequence_group
    value: '14005000'
comments:
- ''
from_schema: https://example.org/pcdc/schema
rank: 1000
slot_uri: ncit:C172679
alias: age_lost_to_follow_up
domain_of:
- SurvivalCharacteristics
range: integer
required: false
multivalued: true

```
</details>