# Enum: OffTypeEnum 



URI: [OffTypeEnum](OffTypeEnum.md)

## Permissible Values

| Value | Meaning | Description |
| --- | --- | --- |
| Protocol Therapy | ncit:C173257 | No longer receiving protocol therapy |
| Study | ncit:C29851 | No longer participating in a study; not being followed and will not be retrea... |




## Slots

| Name | Description |
| ---  | --- |
| [off_type](off_type.md) |  |






## Identifier and Mapping Information







### Schema Source


* from schema: https://example.org/pcdc/schema






## LinkML Source

<details>
```yaml
name: OffTypeEnum
from_schema: https://example.org/pcdc/schema
rank: 1000
permissible_values:
  Protocol Therapy:
    text: Protocol Therapy
    description: No longer receiving protocol therapy.
    meaning: ncit:C173257
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.OffProtocolTherapyOrStudy.off_type.Protocol Therapy
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '13004001'
    comments:
    - ''
  Study:
    text: Study
    description: No longer participating in a study; not being followed and will not
      be retreated.
    meaning: ncit:C29851
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.OffProtocolTherapyOrStudy.off_type.Study
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '13004002'
    comments:
    - ''

```
</details>
