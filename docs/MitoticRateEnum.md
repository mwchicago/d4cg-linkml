# Enum: MitoticRateEnum 



URI: [MitoticRateEnum](MitoticRateEnum.md)

## Permissible Values

| Value | Meaning | Description |
| --- | --- | --- |
| Score 1: 0-9 Mitoses per 10 HPF | ncit:C138983 | A finding of less than or equal to 3 mitoses per mm2 (less than or equal to 7... |
| Score 2: 10-19 Mitoses per 10 HPF | ncit:C138984 | A finding of 4-7 mitoses per mm2 (8-14 per 10 hpf) |
| Score 3: > 19 Mitoses per 10 HPF | ncit:C138985 | A finding of greater than or equal to 8 mitoses per mm2 (greater than 15 per ... |
| Unknown | ncit:C17998 | Reported as unknown by the data contributor |




## Slots

| Name | Description |
| ---  | --- |
| [mitotic_rate](mitotic_rate.md) |  |






## Identifier and Mapping Information







### Schema Source


* from schema: https://example.org/pcdc/schema






## LinkML Source

<details>
```yaml
name: MitoticRateEnum
from_schema: https://example.org/pcdc/schema
rank: 1000
permissible_values:
  'Score 1: 0-9 Mitoses per 10 HPF':
    text: 'Score 1: 0-9 Mitoses per 10 HPF'
    description: A finding of less than or equal to 3 mitoses per mm2 (less than or
      equal to 7 per 10 hpf).
    meaning: ncit:C138983
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: 'pcdc.GeneticAnalysis.mitotic_rate.Score 1: 0-9 Mitoses per 10 HPF'
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '18056001'
    comments:
    - ''
  'Score 2: 10-19 Mitoses per 10 HPF':
    text: 'Score 2: 10-19 Mitoses per 10 HPF'
    description: A finding of 4-7 mitoses per mm2 (8-14 per 10 hpf).
    meaning: ncit:C138984
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: 'pcdc.GeneticAnalysis.mitotic_rate.Score 2: 10-19 Mitoses per 10
            HPF'
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '18056002'
    comments:
    - ''
  'Score 3: > 19 Mitoses per 10 HPF':
    text: 'Score 3: > 19 Mitoses per 10 HPF'
    description: A finding of greater than or equal to 8 mitoses per mm2 (greater
      than 15 per 10 hpf).
    meaning: ncit:C138985
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: 'pcdc.GeneticAnalysis.mitotic_rate.Score 3: > 19 Mitoses per 10
            HPF'
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '18056003'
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
          entity: pcdc.GeneticAnalysis.mitotic_rate.Unknown
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '18056888'
    comments:
    - ''

```
</details>
