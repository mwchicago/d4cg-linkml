# Enum: ProcedureTypeEnum 



URI: [ProcedureTypeEnum](ProcedureTypeEnum.md)

## Permissible Values

| Value | Meaning | Description |
| --- | --- | --- |
| Biopsy | ncit:C15189 | The removal of tissue specimens or fluid from the living body for microscopic... |
| Fine Needle Aspiration | ncit:C15361 | The removal of tissue or fluid with a thin needle for examination under a mic... |
| Surgery | ncit:C17173 | The branch of medical science that treats disease or injury by operative proc... |
| Other | ncit:C17649 | Different than the one(s) previously specified or mentioned |
| Unknown | ncit:17998 | Reported as unknown by the data contributor |
| Not Reported | ncit:43234 | Not provided or available |




## Slots

| Name | Description |
| ---  | --- |
| [procedure_type](procedure_type.md) |  |






## Identifier and Mapping Information







### Schema Source


* from schema: https://example.org/pcdc/schema






## LinkML Source

<details>
```yaml
name: ProcedureTypeEnum
from_schema: https://example.org/pcdc/schema
rank: 1000
permissible_values:
  Biopsy:
    text: Biopsy
    description: The removal of tissue specimens or fluid from the living body for
      microscopic examination, performed to establish a diagnosis.
    meaning: ncit:C15189
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.BiopsyAndSurgicalProcedures.procedure_type.Biopsy
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '26007777'
    comments:
    - ''
  Fine Needle Aspiration:
    text: Fine Needle Aspiration
    description: The removal of tissue or fluid with a thin needle for examination
      under a microscope.
    meaning: ncit:C15361
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.BiopsyAndSurgicalProcedures.procedure_type.Fine Needle Aspiration
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '26007777'
    comments:
    - ''
  Surgery:
    text: Surgery
    description: The branch of medical science that treats disease or injury by operative
      procedures.
    meaning: ncit:C17173
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.BiopsyAndSurgicalProcedures.procedure_type.Surgery
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '26007777'
    comments:
    - ''
  Other:
    text: Other
    description: Different than the one(s) previously specified or mentioned.
    meaning: ncit:C17649
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.BiopsyAndSurgicalProcedures.procedure_type.Other
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '26007888'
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
          entity: pcdc.BiopsyAndSurgicalProcedures.procedure_type.Unknown
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '26007888'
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
          entity: pcdc.BiopsyAndSurgicalProcedures.procedure_type.Not Reported
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '26007999'
    comments:
    - ''

```
</details>
