# Enum: InterimResponseEnum 



URI: [InterimResponseEnum](InterimResponseEnum.md)

## Permissible Values

| Value | Meaning | Description |
| --- | --- | --- |
| Rapid Early Response (Adequate) | ncit:C185658 | An evaluation prior to the completion of therapy that the individual is respo... |
| Slow Early Response (Inadequate) | ncit:C185659 | An evaluation prior to the completion of therapy that the individual is respo... |
| Progressive Disease | ncit:C35571 | A clinical, pathologic, and/or molecular finding indicating that the course o... |




## Slots

| Name | Description |
| ---  | --- |
| [interim_response](interim_response.md) |  |






## Identifier and Mapping Information







### Schema Source


* from schema: https://example.org/pcdc/schema






## LinkML Source

<details>
```yaml
name: InterimResponseEnum
from_schema: https://example.org/pcdc/schema
rank: 1000
permissible_values:
  Rapid Early Response (Adequate):
    text: Rapid Early Response (Adequate)
    description: An evaluation prior to the completion of therapy that the individual
      is responding rapidly to therapy.
    meaning: ncit:C185658
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.SubjectResponse.interim_response.Rapid Early Response (Adequate)
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '33015001'
    comments:
    - ''
  Slow Early Response (Inadequate):
    text: Slow Early Response (Inadequate)
    description: An evaluation prior to the completion of therapy that the individual
      is responding slowly to therapy.
    meaning: ncit:C185659
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.SubjectResponse.interim_response.Slow Early Response (Inadequate)
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '33015002'
    comments:
    - ''
  Progressive Disease:
    text: Progressive Disease
    description: A clinical, pathologic, and/or molecular finding indicating that
      the course of a disease is worsening in terms of extent or severity.
    meaning: ncit:C35571
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.SubjectResponse.interim_response.Progressive Disease
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '33015003'
    comments:
    - ''

```
</details>
