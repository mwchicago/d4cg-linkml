# Enum: ProtocolProcedureEnum 



URI: [ProtocolProcedureEnum](ProtocolProcedureEnum.md)

## Permissible Values

| Value | Meaning | Description |
| --- | --- | --- |
| Yes | ncit:C49488 | The affirmative response to a question |
| No | ncit:C49487 | The non-affirmative response to a question |




## Slots

| Name | Description |
| ---  | --- |
| [protocol_procedure](protocol_procedure.md) |  |






## Identifier and Mapping Information







### Schema Source


* from schema: https://example.org/pcdc/schema






## LinkML Source

<details>
```yaml
name: ProtocolProcedureEnum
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
          entity: pcdc.BiopsyAndSurgicalProcedures.protocol_procedure.Yes
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '26004001'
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
          entity: pcdc.BiopsyAndSurgicalProcedures.protocol_procedure.No
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '26004002'
    comments:
    - ''

```
</details>
