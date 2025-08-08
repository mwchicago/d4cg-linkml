# Enum: StateEnum 



URI: [StateEnum](StateEnum.md)

## Permissible Values

| Value | Meaning | Description |
| --- | --- | --- |
| Present | ncit:C25626 | Being or existing in a specified place or at the specified time |
| Absent | ncit:C48190 | Not existing in a specified place at a specified time |
| Not Evaluated | ncit:C103424 | Not all target lesions were assessed |




## Slots

| Name | Description |
| ---  | --- |
| [state](state.md) |  |






## Identifier and Mapping Information







### Schema Source


* from schema: https://example.org/pcdc/schema






## LinkML Source

<details>
```yaml
name: StateEnum
from_schema: https://example.org/pcdc/schema
rank: 1000
permissible_values:
  Present:
    text: Present
    description: Being or existing in a specified place or at the specified time.
    meaning: ncit:C25626
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.DiseaseSiteAssessment.state.Present
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '24008001'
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
          entity: pcdc.DiseaseSiteAssessment.state.Absent
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '24008002'
    comments:
    - ''
  Not Evaluated:
    text: Not Evaluated
    description: Not all target lesions were assessed. Or not all non-target lesions
      were assessed.
    meaning: ncit:C103424
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.DiseaseSiteAssessment.state.Not Evaluated
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '24008003'
    comments:
    - ''

```
</details>
