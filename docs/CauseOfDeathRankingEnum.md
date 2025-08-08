# Enum: CauseOfDeathRankingEnum 



URI: [CauseOfDeathRankingEnum](CauseOfDeathRankingEnum.md)

## Permissible Values

| Value | Meaning | Description |
| --- | --- | --- |
| Primary | ncit:C99531 | The first significant event which ultimately led to death |
| Contributory | ncit:C168948 | Any factor contributing to the cause of death |
| Not Reported | ncit:C43234 | Not provided or available |




## Slots

| Name | Description |
| ---  | --- |
| [cause_of_death_ranking](cause_of_death_ranking.md) |  |






## Identifier and Mapping Information







### Schema Source


* from schema: https://example.org/pcdc/schema






## LinkML Source

<details>
```yaml
name: CauseOfDeathRankingEnum
from_schema: https://example.org/pcdc/schema
rank: 1000
permissible_values:
  Primary:
    text: Primary
    description: The first significant event which ultimately led to death.
    meaning: ncit:C99531
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.SurvivalCharacteristics.cause_of_death_ranking.Primary
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '14010001'
    comments:
    - ''
  Contributory:
    text: Contributory
    description: Any factor contributing to the cause of death.
    meaning: ncit:C168948
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.SurvivalCharacteristics.cause_of_death_ranking.Contributory
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '14010002'
    comments:
    - ''
  Not Reported:
    text: Not Reported
    description: Not provided or available.
    meaning: ncit:C43234
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.SurvivalCharacteristics.cause_of_death_ranking.Not Reported
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '14010999'
    comments:
    - ''

```
</details>
