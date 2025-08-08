# Enum: AdministrationStatusEnum 



URI: [AdministrationStatusEnum](AdministrationStatusEnum.md)

## Permissible Values

| Value | Meaning | Description |
| --- | --- | --- |
| Medication Administered | ncit:C173298 | An indication that medication was administered |
| Medication Not Administered | ncit:C173299 | An indication that medication was not administered |
| Unknown | ncit:C17998 | Reported as unknown by the data contributor |
| Not Reported | ncit:C43234 | Not provided or available |




## Slots

| Name | Description |
| ---  | --- |
| [administration_status](administration_status.md) |  |






## Identifier and Mapping Information







### Schema Source


* from schema: https://example.org/pcdc/schema






## LinkML Source

<details>
```yaml
name: AdministrationStatusEnum
from_schema: https://example.org/pcdc/schema
rank: 1000
permissible_values:
  Medication Administered:
    text: Medication Administered
    description: An indication that medication was administered.
    meaning: ncit:C173298
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.Medication.administration_status.Medication Administered
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '27008001'
    comments:
    - ''
  Medication Not Administered:
    text: Medication Not Administered
    description: An indication that medication was not administered.
    meaning: ncit:C173299
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.Medication.administration_status.Medication Not Administered
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '27008002'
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
          entity: pcdc.Medication.administration_status.Unknown
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '27008888'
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
          entity: pcdc.Medication.administration_status.Not Reported
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '27008999'
    comments:
    - ''

```
</details>
