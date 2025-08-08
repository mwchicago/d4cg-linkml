# Enum: AltStatusEnum 



URI: [AltStatusEnum](AltStatusEnum.md)

## Permissible Values

| Value | Meaning | Description |
| --- | --- | --- |
| Positive | ncit:C35682 | A finding of abnormality following an examination or observation confirming s... |
| Negative | ncit:C38757 | A finding of normality following an examination or investigation looking for ... |
| Not Done | ncit:C49484 | Indicates a task, process or examination that has either not been initiated o... |




## Slots

| Name | Description |
| ---  | --- |
| [alt_status](alt_status.md) |  |






## Identifier and Mapping Information







### Schema Source


* from schema: https://example.org/pcdc/schema






## LinkML Source

<details>
```yaml
name: AltStatusEnum
from_schema: https://example.org/pcdc/schema
rank: 1000
permissible_values:
  Positive:
    text: Positive
    description: A finding of abnormality following an examination or observation
      confirming something, such as the presence of a disease, condition, or microorganism.
    meaning: ncit:C35682
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.GeneticAnalysis.alt_status.Positive
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '18057001'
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
          entity: pcdc.GeneticAnalysis.alt_status.Negative
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '18057002'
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
          entity: pcdc.GeneticAnalysis.alt_status.Not Done
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '18057003'
    comments:
    - ''

```
</details>
