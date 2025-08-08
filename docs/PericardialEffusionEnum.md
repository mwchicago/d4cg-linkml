# Enum: PericardialEffusionEnum 



URI: [PericardialEffusionEnum](PericardialEffusionEnum.md)

## Permissible Values

| Value | Meaning | Description |
| --- | --- | --- |
| No | ncit:C49487 | The non-affirmative response to a question |
| Yes | ncit:C49488 | The affirmative response to a question |




## Slots

| Name | Description |
| ---  | --- |
| [pericardial_effusion](pericardial_effusion.md) |  |






## Identifier and Mapping Information







### Schema Source


* from schema: https://example.org/pcdc/schema






## LinkML Source

<details>
```yaml
name: PericardialEffusionEnum
from_schema: https://example.org/pcdc/schema
rank: 1000
permissible_values:
  'No':
    text: 'No'
    description: The non-affirmative response to a question.
    meaning: ncit:C49487
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.DiseaseSiteAssessment.pericardial_effusion.No
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '24026001'
    comments:
    - ''
  'Yes':
    text: 'Yes'
    description: The affirmative response to a question.
    meaning: ncit:C49488
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.DiseaseSiteAssessment.pericardial_effusion.Yes
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '24026002'
    comments:
    - ''

```
</details>
