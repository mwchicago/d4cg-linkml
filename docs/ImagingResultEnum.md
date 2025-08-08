# Enum: ImagingResultEnum 



URI: [ImagingResultEnum](ImagingResultEnum.md)

## Permissible Values

| Value | Meaning | Description |
| --- | --- | --- |
| Positive | ncit:C38758 | A finding of abnormality following an examination or observation confirming s... |
| Negative | ncit:C38757 | A finding of normality following an examination or investigation looking for ... |
| Equivocal | ncit:C178921 | A laboratory test result that indicates that a specific disease, condition, o... |




## Slots

| Name | Description |
| ---  | --- |
| [imaging_result](imaging_result.md) |  |






## Identifier and Mapping Information







### Schema Source


* from schema: https://example.org/pcdc/schema






## LinkML Source

<details>
```yaml
name: ImagingResultEnum
from_schema: https://example.org/pcdc/schema
rank: 1000
permissible_values:
  Positive:
    text: Positive
    description: A finding of abnormality following an examination or observation
      confirming something, such as the presence of a disease, condition, or microorganism.
    meaning: ncit:C38758
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.DiseaseCharacteristics.imaging_result.Positive
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '25006001'
    comments:
    - ''
  Negative:
    text: Negative
    description: A finding of normality following an examination or investigation
      looking for the presence of a microorganism, disease, or condition.
    meaning: ncit:C38757
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.DiseaseCharacteristics.imaging_result.Negative
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '25006002'
    comments:
    - ''
  Equivocal:
    text: Equivocal
    description: A laboratory test result that indicates that a specific disease,
      condition, or attribute being assessed is not clearly present or absent.
    meaning: ncit:C178921
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.DiseaseCharacteristics.imaging_result.Equivocal
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '25006003'
    comments:
    - ''

```
</details>
