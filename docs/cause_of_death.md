

# Slot: cause_of_death 



URI: [ncit:C81239](http://purl.obolibrary.org/obo/NCIT_C81239)
Alias: cause_of_death

<!-- no inheritance hierarchy -->





## Applicable Classes

| Name | Description | Modifies Slot |
| --- | --- | --- |
| [SurvivalCharacteristics](SurvivalCharacteristics.md) |  |  no  |







## Properties

* Range: [CauseOfDeathEnum](CauseOfDeathEnum.md)

* Multivalued: True





## Comments

* D4CGNote: If multiple causes of death, include one observation per cause of death. However, only one cause of death can have the varaiable CAUSE_OF_DEATH_RANKING=Primary. | D4CGNote: Only fill in this variable if LKSS is "Dead".

## Identifier and Mapping Information





### Annotations

| property | value |
| --- | --- |
| sequence_group | 14006000 |




### Schema Source


* from schema: https://example.org/pcdc/schema




## Mappings

| Mapping Type | Mapped Value |
| ---  | ---  |
| self | ncit:C81239 |
| native | pcdc:cause_of_death |




## LinkML Source

<details>
```yaml
name: cause_of_death
extensions:
  provenance:
    tag: provenance
    value:
    - agent: mwatkins
      entity: pcdc.SurvivalCharacteristics.cause_of_death
      type: authored
      method: script
      description: Initializing PCDC Data Model LinkML schema.
      date: '20250808'
annotations:
  sequence_group:
    tag: sequence_group
    value: '14006000'
comments:
- 'D4CGNote: If multiple causes of death, include one observation per cause of death.
  However, only one cause of death can have the varaiable CAUSE_OF_DEATH_RANKING=Primary.
  | D4CGNote: Only fill in this variable if LKSS is "Dead".'
from_schema: https://example.org/pcdc/schema
rank: 1000
slot_uri: ncit:C81239
alias: cause_of_death
domain_of:
- SurvivalCharacteristics
range: CauseOfDeathEnum
required: false
multivalued: true

```
</details>