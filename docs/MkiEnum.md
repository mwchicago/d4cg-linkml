# Enum: MkiEnum 



URI: [MkiEnum](MkiEnum.md)

## Permissible Values

| Value | Meaning | Description |
| --- | --- | --- |
| Low (<2% or <100/5,000 cells) |  |  |
| Intermediate (2-4% or 100 to <200/5,000 cells) |  |  |
| High (>4% or >200/5,000 cells) |  |  |
| Unknown |  |  |
| Not Reported |  |  |




## Slots

| Name | Description |
| ---  | --- |
| [mki](mki.md) |  |






## Identifier and Mapping Information







### Schema Source


* from schema: https://example.org/pcdc/schema






## LinkML Source

<details>
```yaml
name: MkiEnum
from_schema: https://example.org/pcdc/schema
rank: 1000
permissible_values:
  Low (<2% or <100/5,000 cells):
    text: Low (<2% or <100/5,000 cells)
    description: ''
    meaning: ''
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.DiseaseCharacteristics.mki.Low (<2% or <100/5,000 cells)
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '25014001'
    comments:
    - ''
  Intermediate (2-4% or 100 to <200/5,000 cells):
    text: Intermediate (2-4% or 100 to <200/5,000 cells)
    description: ''
    meaning: ''
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.DiseaseCharacteristics.mki.Intermediate (2-4% or 100 to <200/5,000
            cells)
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '25014002'
    comments:
    - ''
  High (>4% or >200/5,000 cells):
    text: High (>4% or >200/5,000 cells)
    description: ''
    meaning: ''
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.DiseaseCharacteristics.mki.High (>4% or >200/5,000 cells)
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '25014003'
    comments:
    - ''
  Unknown:
    text: Unknown
    description: ''
    meaning: ''
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.DiseaseCharacteristics.mki.Unknown
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '25014888'
    comments:
    - ''
  Not Reported:
    text: Not Reported
    description: ''
    meaning: ''
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.DiseaseCharacteristics.mki.Not Reported
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '25014999'
    comments:
    - ''

```
</details>
