# Enum: ModificationBasisEnum 



URI: [ModificationBasisEnum](ModificationBasisEnum.md)

## Permissible Values

| Value | Meaning | Description |
| --- | --- | --- |
| Per Protocol | ncit:C181023 | Subject is receiving treatment based on protocol |
| Clinical Indication | ncit:C185637 | Signs and/or symptoms leading a practitioner to recommend a particular clinic... |
| Unknown | ncit:C17998 | Reported as unknown by the data contributor |




## Slots

| Name | Description |
| ---  | --- |
| [modification_basis](modification_basis.md) |  |






## Identifier and Mapping Information







### Schema Source


* from schema: https://example.org/pcdc/schema






## LinkML Source

<details>
```yaml
name: ModificationBasisEnum
from_schema: https://example.org/pcdc/schema
rank: 1000
permissible_values:
  Per Protocol:
    text: Per Protocol
    description: "Subject is receiving treatment based on protocol.\t"
    meaning: ncit:C181023
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.ProtocolTreatmentModifications.modification_basis.Per Protocol
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '28005001'
    comments:
    - ''
  Clinical Indication:
    text: Clinical Indication
    description: "Signs and/or symptoms leading a practitioner to recommend a particular\
      \ clinical intervention.\t"
    meaning: ncit:C185637
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.ProtocolTreatmentModifications.modification_basis.Clinical
            Indication
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '28005002'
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
          entity: pcdc.ProtocolTreatmentModifications.modification_basis.Unknown
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '28005888'
    comments:
    - ''

```
</details>
