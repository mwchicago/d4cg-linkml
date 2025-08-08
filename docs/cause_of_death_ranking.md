

# Slot: cause_of_death_ranking 



URI: [ncit:C168932](http://purl.obolibrary.org/obo/NCIT_C168932)
Alias: cause_of_death_ranking

<!-- no inheritance hierarchy -->





## Applicable Classes

| Name | Description | Modifies Slot |
| --- | --- | --- |
| [SurvivalCharacteristics](SurvivalCharacteristics.md) |  |  no  |







## Properties

* Range: [CauseOfDeathRankingEnum](CauseOfDeathRankingEnum.md)

* Multivalued: True





## Comments

* D4CGNote: There may be multiple contributory causes of death, but only one primary cause of death. | D4CGNote: Only fill in this variable if LKSS is "Dead"

## Identifier and Mapping Information





### Annotations

| property | value |
| --- | --- |
| sequence_group | 14010000 |




### Schema Source


* from schema: https://example.org/pcdc/schema




## Mappings

| Mapping Type | Mapped Value |
| ---  | ---  |
| self | ncit:C168932 |
| native | pcdc:cause_of_death_ranking |




## LinkML Source

<details>
```yaml
name: cause_of_death_ranking
extensions:
  provenance:
    tag: provenance
    value:
    - agent: mwatkins
      entity: pcdc.SurvivalCharacteristics.cause_of_death_ranking
      type: authored
      method: script
      description: Initializing PCDC Data Model LinkML schema.
      date: '20250808'
annotations:
  sequence_group:
    tag: sequence_group
    value: '14010000'
comments:
- 'D4CGNote: There may be multiple contributory causes of death, but only one primary
  cause of death. | D4CGNote: Only fill in this variable if LKSS is "Dead"'
from_schema: https://example.org/pcdc/schema
rank: 1000
slot_uri: ncit:C168932
alias: cause_of_death_ranking
domain_of:
- SurvivalCharacteristics
range: CauseOfDeathRankingEnum
required: false
multivalued: true

```
</details>