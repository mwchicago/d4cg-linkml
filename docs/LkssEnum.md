# Enum: LkssEnum 



URI: [LkssEnum](LkssEnum.md)

## Permissible Values

| Value | Meaning | Description |
| --- | --- | --- |
| Alive | ncit:C37987 | Showing characteristics of life; displaying signs of life |
| Dead | ncit:C28554 | The cessation of life |
| Unknown | ncit:C17998 | Reported as unknown by the data contributor |




## Slots

| Name | Description |
| ---  | --- |
| [lkss](lkss.md) |  |






## Identifier and Mapping Information







### Schema Source


* from schema: https://example.org/pcdc/schema






## LinkML Source

<details>
```yaml
name: LkssEnum
from_schema: https://example.org/pcdc/schema
rank: 1000
permissible_values:
  Alive:
    text: Alive
    description: Showing characteristics of life; displaying signs of life.
    meaning: ncit:C37987
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.SurvivalCharacteristics.lkss.Alive
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '14004001'
    comments:
    - ''
  Dead:
    text: Dead
    description: The cessation of life.
    meaning: ncit:C28554
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.SurvivalCharacteristics.lkss.Dead
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '14004002'
    comments:
    - ''
  Unknown:
    text: Unknown
    description: Reported as unknown by the data contributor.
    meaning: ncit:C17998
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.SurvivalCharacteristics.lkss.Unknown
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '14004888'
    comments:
    - ''

```
</details>
