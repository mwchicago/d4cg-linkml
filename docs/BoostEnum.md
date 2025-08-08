# Enum: BoostEnum 



URI: [BoostEnum](BoostEnum.md)

## Permissible Values

| Value | Meaning | Description |
| --- | --- | --- |
| Yes | ncit:C49488 | The affirmative response to a question |
| No | ncit:C49487 | The non-affirmative response to a question |
| Unknown | ncit:17998 | Reported as unknown by the data contributor |
| Not Reported | ncit:43234 | Not provided or available |




## Slots

| Name | Description |
| ---  | --- |
| [boost](boost.md) |  |






## Identifier and Mapping Information







### Schema Source


* from schema: https://example.org/pcdc/schema






## LinkML Source

<details>
```yaml
name: BoostEnum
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
          entity: pcdc.RadiationTherapy.boost.Yes
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '29013001'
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
          entity: pcdc.RadiationTherapy.boost.No
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '29013002'
    comments:
    - ''
  Unknown:
    text: Unknown
    description: Reported as unknown by the data contributor.
    meaning: ncit:17998
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.RadiationTherapy.boost.Unknown
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '29013888'
    comments:
    - ''
  Not Reported:
    text: Not Reported
    description: Not provided or available.
    meaning: ncit:43234
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.RadiationTherapy.boost.Not Reported
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '29013999'
    comments:
    - ''

```
</details>
