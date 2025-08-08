# Enum: DeauvilleScoreEnum 



URI: [DeauvilleScoreEnum](DeauvilleScoreEnum.md)

## Permissible Values

| Value | Meaning | Description |
| --- | --- | --- |
| Score 1 | ncit:C99728 | The results of the positron emission tomography are negative; there is no det... |
| Score 2 | ncit:C99747 | The results of the positron emission tomography are negative; the tracer upta... |
| Score 3 | ncit:C99748 | The results of the positron emission tomography are negative; the tracer upta... |
| Score 4 | ncit:C99749 | The results of the positron emission tomography are positive; the tracer upta... |
| Score 5 | ncit:C99750 | The results of the positron emission tomography are positive; the tracer upta... |




## Slots

| Name | Description |
| ---  | --- |
| [deauville_score](deauville_score.md) |  |






## Identifier and Mapping Information







### Schema Source


* from schema: https://example.org/pcdc/schema






## LinkML Source

<details>
```yaml
name: DeauvilleScoreEnum
from_schema: https://example.org/pcdc/schema
rank: 1000
permissible_values:
  Score 1:
    text: Score 1
    description: The results of the positron emission tomography are negative; there
      is no detectable abnormal tracer uptake.
    meaning: ncit:C99728
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.DiseaseCharacteristics.deauville_score.Score 1
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '25007001'
    comments:
    - ''
  Score 2:
    text: Score 2
    description: The results of the positron emission tomography are negative; the
      tracer uptake is less than or equal to the mediastinum.
    meaning: ncit:C99747
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.DiseaseCharacteristics.deauville_score.Score 2
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '25007002'
    comments:
    - ''
  Score 3:
    text: Score 3
    description: The results of the positron emission tomography are negative; the
      tracer uptake is greater than the mediastinum but less than or equal to the
      liver.
    meaning: ncit:C99748
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.DiseaseCharacteristics.deauville_score.Score 3
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '25007003'
    comments:
    - ''
  Score 4:
    text: Score 4
    description: The results of the positron emission tomography are positive; the
      tracer uptake is moderately more than the liver uptake, at any disease site.
    meaning: ncit:C99749
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.DiseaseCharacteristics.deauville_score.Score 4
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '25007004'
    comments:
    - ''
  Score 5:
    text: Score 5
    description: The results of the positron emission tomography are positive; the
      tracer uptake is markedly increased at any disease site.
    meaning: ncit:C99750
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.DiseaseCharacteristics.deauville_score.Score 5
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '25007005'
    comments:
    - ''

```
</details>
