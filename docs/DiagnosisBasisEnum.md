# Enum: DiagnosisBasisEnum 



URI: [DiagnosisBasisEnum](DiagnosisBasisEnum.md)

## Permissible Values

| Value | Meaning | Description |
| --- | --- | --- |
| Histological | ncit:C25526 | Pertaining to the combined microscopic physical features of cells and their s... |
| Integrated | ncit:C165682 | Combining things, people, or ideas of different types in one effective unit, ... |




## Slots

| Name | Description |
| ---  | --- |
| [diagnosis_basis](diagnosis_basis.md) |  |






## Identifier and Mapping Information







### Schema Source


* from schema: https://example.org/pcdc/schema






## LinkML Source

<details>
```yaml
name: DiagnosisBasisEnum
from_schema: https://example.org/pcdc/schema
rank: 1000
permissible_values:
  Histological:
    text: Histological
    description: Pertaining to the combined microscopic physical features of cells
      and their surrounding extracellular environment in tissues.
    meaning: ncit:C25526
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.Diagnosis.diagnosis_basis.Histological
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '22005001'
    comments:
    - ''
  Integrated:
    text: Integrated
    description: Combining things, people, or ideas of different types in one effective
      unit, group, or system.
    meaning: ncit:C165682
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.Diagnosis.diagnosis_basis.Integrated
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '22005002'
    comments:
    - ''

```
</details>
