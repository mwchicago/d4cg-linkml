# Enum: RevisedInpcEnum 



URI: [RevisedInpcEnum](RevisedInpcEnum.md)

## Permissible Values

| Value | Meaning | Description |
| --- | --- | --- |
| Favorable | ncit:C102560 | Expressing something as positive, advantageous or desired |
| Unfavorable | ncit:C102561 | Expressing something as negative, undesired or adverse |
| Unknown | ncit:C17998 | Reported as unknown by the data contributor |
| Not Reported | ncit:C43234 | Not provided or available |




## Slots

| Name | Description |
| ---  | --- |
| [revised_inpc](revised_inpc.md) |  |






## Identifier and Mapping Information







### Schema Source


* from schema: https://example.org/pcdc/schema






## LinkML Source

<details>
```yaml
name: RevisedInpcEnum
from_schema: https://example.org/pcdc/schema
rank: 1000
permissible_values:
  Favorable:
    text: Favorable
    description: Expressing something as positive, advantageous or desired.
    meaning: ncit:C102560
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.Diagnosis.revised_inpc.Favorable
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '22020001'
    comments:
    - ''
  Unfavorable:
    text: Unfavorable
    description: Expressing something as negative, undesired or adverse.
    meaning: ncit:C102561
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.Diagnosis.revised_inpc.Unfavorable
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '22020002'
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
          entity: pcdc.Diagnosis.revised_inpc.Unknown
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '22020888'
    comments:
    - ''
  Not Reported:
    text: Not Reported
    description: Not provided or available.
    meaning: ncit:C43234
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.Diagnosis.revised_inpc.Not Reported
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '22020999'
    comments:
    - ''

```
</details>
