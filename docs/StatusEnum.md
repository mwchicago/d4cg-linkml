# Enum: StatusEnum 



URI: [StatusEnum](StatusEnum.md)

## Permissible Values

| Value | Meaning | Description |
| --- | --- | --- |
| Present | ncit:C25626 | A finding of abnormality following an examination or observation confirming s... |
| Absent | ncit:C48190 | Not existing in a specified place at a specified time |
| Not Done | ncit:C49484 | Indicates a task, process or examination that has either not been initiated o... |
| Unknown | ncit:C17998 | Reported as unknown by the data contributor |




## Slots

| Name | Description |
| ---  | --- |
| [status](status.md) |  |






## Identifier and Mapping Information







### Schema Source


* from schema: https://example.org/pcdc/schema






## LinkML Source

<details>
```yaml
name: StatusEnum
from_schema: https://example.org/pcdc/schema
rank: 1000
permissible_values:
  Present:
    text: Present
    description: A finding of abnormality following an examination or observation
      confirming something, such as the presence of a disease, condition, or microorganism.
    meaning: ncit:C25626
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.DiseaseSiteAssessment.status.Present
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '24007001'
    comments:
    - ''
  Absent:
    text: Absent
    description: Not existing in a specified place at a specified time.
    meaning: ncit:C48190
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.DiseaseSiteAssessment.status.Absent
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '24007002'
    comments:
    - ''
  Not Done:
    text: Not Done
    description: Indicates a task, process or examination that has either not been
      initiated or not been completed.
    meaning: ncit:C49484
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.GeneticAnalysis.status.Not Done
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '18014003'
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
          entity: pcdc.DiseaseSiteAssessment.status.Unknown
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '24007888'
    comments:
    - ''

```
</details>
