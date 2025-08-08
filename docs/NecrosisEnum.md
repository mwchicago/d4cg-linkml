# Enum: NecrosisEnum 



URI: [NecrosisEnum](NecrosisEnum.md)

## Permissible Values

| Value | Meaning | Description |
| --- | --- | --- |
| Score 0: No Necrosis |  |  |
| <50% Necrosis |  |  |
| >=50% Necrosis |  |  |
| Unknown |  |  |




## Slots

| Name | Description |
| ---  | --- |
| [necrosis](necrosis.md) |  |






## Identifier and Mapping Information







### Schema Source


* from schema: https://example.org/pcdc/schema






## LinkML Source

<details>
```yaml
name: NecrosisEnum
from_schema: https://example.org/pcdc/schema
rank: 1000
permissible_values:
  'Score 0: No Necrosis':
    text: 'Score 0: No Necrosis'
    description: ''
    meaning: ''
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: 'pcdc.SubjectResponse.necrosis.Score 0: No Necrosis'
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '33021001'
    comments:
    - ''
  <50% Necrosis:
    text: <50% Necrosis
    description: ''
    meaning: ''
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.SubjectResponse.necrosis.<50% Necrosis
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '33021002'
    comments:
    - ''
  '>=50% Necrosis':
    text: '>=50% Necrosis'
    description: ''
    meaning: ''
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.SubjectResponse.necrosis.>=50% Necrosis
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '33021003'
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
          entity: pcdc.SubjectResponse.necrosis.Unknown
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '33021888'
    comments:
    - ''

```
</details>
