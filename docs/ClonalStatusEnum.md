# Enum: ClonalStatusEnum 



URI: [ClonalStatusEnum](ClonalStatusEnum.md)

## Permissible Values

| Value | Meaning | Description |
| --- | --- | --- |
| Clonal (>20%) |  |  |
| Subclonal (<20%) |  |  |




## Slots

| Name | Description |
| ---  | --- |
| [clonal_status](clonal_status.md) |  |






## Identifier and Mapping Information







### Schema Source


* from schema: https://example.org/pcdc/schema






## LinkML Source

<details>
```yaml
name: ClonalStatusEnum
from_schema: https://example.org/pcdc/schema
rank: 1000
permissible_values:
  Clonal (>20%):
    text: Clonal (>20%)
    description: ''
    meaning: ''
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.GeneticAnalysis.clonal_status.Clonal (>20%)
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '18054001'
    comments:
    - ''
  Subclonal (<20%):
    text: Subclonal (<20%)
    description: ''
    meaning: ''
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.GeneticAnalysis.clonal_status.Subclonal (<20%)
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '18054002'
    comments:
    - ''

```
</details>
