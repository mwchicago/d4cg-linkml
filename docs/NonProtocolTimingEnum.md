# Enum: NonProtocolTimingEnum 



URI: [NonProtocolTimingEnum](NonProtocolTimingEnum.md)

## Permissible Values

| Value | Meaning | Description |
| --- | --- | --- |
| Prior to Study | ncit:C175039 | The time period before the study |
| After Study Completion | ncit:C175040 | The time period after the completion of the study |




## Slots

| Name | Description |
| ---  | --- |
| [non_protocol_timing](non_protocol_timing.md) |  |






## Identifier and Mapping Information







### Schema Source


* from schema: https://example.org/pcdc/schema






## LinkML Source

<details>
```yaml
name: NonProtocolTimingEnum
from_schema: https://example.org/pcdc/schema
rank: 1000
permissible_values:
  Prior to Study:
    text: Prior to Study
    description: The time period before the study.
    meaning: ncit:C175039
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.StemCellTransplant.non_protocol_timing.Prior to Study
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '30004001'
    comments:
    - ''
  After Study Completion:
    text: After Study Completion
    description: The time period after the completion of the study.
    meaning: ncit:C175040
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.StemCellTransplant.non_protocol_timing.After Study Completion
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '30004002'
    comments:
    - ''

```
</details>
