# Enum: HistologyGradeEnum 



URI: [HistologyGradeEnum](HistologyGradeEnum.md)

## Permissible Values

| Value | Meaning | Description |
| --- | --- | --- |
| Differentiating |  |  |
| FNCLCC, Grade 1 |  | Total tumor differentiation, mitotic count, and necrosis score of 2 or 3 |
| FNCLCC, Grade 2 |  | Total tumor differentiation, mitotic count, and necrosis score of 4 or 5 |
| FNCLCC, Grade 3 |  | Total tumor differentiation, mitotic count, and necrosis score of 6, 7, or 8 |
| FNCLCC, Grade GX |  | Grade cannot be assessed |
| Undifferentiated or Poorly Differentiated |  |  |
| Unknown | ncit:C17998 |  |
| Not Reported | ncit:C17998 | Reported as unknown by the data contributor |




## Slots

| Name | Description |
| ---  | --- |
| [histology_grade](histology_grade.md) |  |






## Identifier and Mapping Information







### Schema Source


* from schema: https://example.org/pcdc/schema






## LinkML Source

<details>
```yaml
name: HistologyGradeEnum
from_schema: https://example.org/pcdc/schema
rank: 1000
permissible_values:
  Differentiating:
    text: Differentiating
    description: ''
    meaning: ''
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.Diagnosis.histology_grade.Differentiating
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '22019777'
    comments:
    - ''
  FNCLCC, Grade 1:
    text: FNCLCC, Grade 1
    description: Total tumor differentiation, mitotic count, and necrosis score of
      2 or 3.
    meaning: ''
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.Diagnosis.histology_grade.FNCLCC, Grade 1
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '22019777'
    comments:
    - ''
  FNCLCC, Grade 2:
    text: FNCLCC, Grade 2
    description: Total tumor differentiation, mitotic count, and necrosis score of
      4 or 5.
    meaning: ''
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.Diagnosis.histology_grade.FNCLCC, Grade 2
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '22019777'
    comments:
    - ''
  FNCLCC, Grade 3:
    text: FNCLCC, Grade 3
    description: Total tumor differentiation, mitotic count, and necrosis score of
      6, 7, or 8.
    meaning: ''
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.Diagnosis.histology_grade.FNCLCC, Grade 3
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '22019777'
    comments:
    - ''
  FNCLCC, Grade GX:
    text: FNCLCC, Grade GX
    description: Grade cannot be assessed.
    meaning: ''
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.Diagnosis.histology_grade.FNCLCC, Grade GX
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '22019777'
    comments:
    - ''
  Undifferentiated or Poorly Differentiated:
    text: Undifferentiated or Poorly Differentiated
    description: ''
    meaning: ''
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.Diagnosis.histology_grade.Undifferentiated or Poorly Differentiated
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '22019777'
    comments:
    - ''
  Unknown:
    text: Unknown
    description: ''
    meaning: ncit:C17998
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.Diagnosis.histology_grade.Unknown
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '22019888'
    comments:
    - ''
  Not Reported:
    text: Not Reported
    description: Reported as unknown by the data contributor.
    meaning: ncit:C17998
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.Diagnosis.histology_grade.Not Reported
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '22019999'
    comments:
    - ''

```
</details>
