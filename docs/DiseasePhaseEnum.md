# Enum: DiseasePhaseEnum 



URI: [DiseasePhaseEnum](DiseasePhaseEnum.md)

## Permissible Values

| Value | Meaning | Description |
| --- | --- | --- |
| Initial Diagnosis | ncit:C156813 | The first diagnosis of the individual's condition |
| Relapse | ncit:C38155 | The return of a disease after a period of remission |
| Progression | ncit:C17747 | A process that manifests as the worsening of a disease over time |
| Refractory | ncit:C38014 | Not responding to treatment |




## Slots

| Name | Description |
| ---  | --- |
| [disease_phase](disease_phase.md) |  |






## Identifier and Mapping Information







### Schema Source


* from schema: https://example.org/pcdc/schema






## LinkML Source

<details>
```yaml
name: DiseasePhaseEnum
from_schema: https://example.org/pcdc/schema
rank: 1000
permissible_values:
  Initial Diagnosis:
    text: Initial Diagnosis
    description: The first diagnosis of the individual's condition.
    meaning: ncit:C156813
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.Timing.disease_phase.Initial Diagnosis
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '12005001'
    comments:
    - ''
  Relapse:
    text: Relapse
    description: The return of a disease after a period of remission.
    meaning: ncit:C38155
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.Timing.disease_phase.Relapse
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '12005002'
    comments:
    - ''
  Progression:
    text: Progression
    description: A process that manifests as the worsening of a disease over time.
    meaning: ncit:C17747
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.Timing.disease_phase.Progression
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '12005003'
    comments:
    - ''
  Refractory:
    text: Refractory
    description: Not responding to treatment.
    meaning: ncit:C38014
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.Timing.disease_phase.Refractory
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '12005004'
    comments:
    - ''

```
</details>
