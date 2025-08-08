# Enum: ConditionStatusEnum 



URI: [ConditionStatusEnum](ConditionStatusEnum.md)

## Permissible Values

| Value | Meaning | Description |
| --- | --- | --- |
| Yes | ncit:C49488 | The affirmative response to a question |
| No | ncit:C49487 | The non-affirmative response to a question |
| Unknown | ncit:C17998 | Reported as unknown by the data contributor |




## Slots

| Name | Description |
| ---  | --- |
| [condition_status](condition_status.md) |  |






## Identifier and Mapping Information







### Schema Source


* from schema: https://example.org/pcdc/schema






## LinkML Source

<details>
```yaml
name: ConditionStatusEnum
from_schema: https://example.org/pcdc/schema
rank: 1000
permissible_values:
  'Yes':
    text: 'Yes'
    description: The affirmative response to a question.
    meaning: ncit:C49488
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.FamilyMedicalHistory.condition_status.Yes
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '15002001'
    comments:
    - ''
  'No':
    text: 'No'
    description: The non-affirmative response to a question.
    meaning: ncit:C49487
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.FamilyMedicalHistory.condition_status.No
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '15002002'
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
          entity: pcdc.FamilyMedicalHistory.condition_status.Unknown
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '15002888'
    comments:
    - ''

```
</details>
