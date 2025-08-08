# Enum: GtsTreatmentEnum 



URI: [GtsTreatmentEnum](GtsTreatmentEnum.md)

## Permissible Values

| Value | Meaning | Description |
| --- | --- | --- |
| Surgery | ncit:C15329 | A diagnostic or treatment procedure performed by manual and/or instrumental m... |
| Chemotherapy | ncit:C15632 | The use of synthetic or naturally-occurring chemicals for the treatment of di... |
| Unknown | ncit:C17998 | Reported as unknown by the data contributor |
| Not Reported | ncit:C43234 | Not provided or available |




## Slots

| Name | Description |
| ---  | --- |
| [gts_treatment](gts_treatment.md) |  |






## Identifier and Mapping Information







### Schema Source


* from schema: https://example.org/pcdc/schema






## LinkML Source

<details>
```yaml
name: GtsTreatmentEnum
from_schema: https://example.org/pcdc/schema
rank: 1000
permissible_values:
  Surgery:
    text: Surgery
    description: A diagnostic or treatment procedure performed by manual and/or instrumental
      means, often involving an incision and the removal or replacement of a diseased
      organ or tissue; of or relating to or involving or used in surgery or requiring
      or amenable to treatment by surgery.
    meaning: ncit:C15329
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.DiseaseCharacteristics.gts_treatment.Surgery
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '25005001'
    comments:
    - ''
  Chemotherapy:
    text: Chemotherapy
    description: The use of synthetic or naturally-occurring chemicals for the treatment
      of diseases.
    meaning: ncit:C15632
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.DiseaseCharacteristics.gts_treatment.Chemotherapy
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '25005002'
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
          entity: pcdc.DiseaseCharacteristics.gts_treatment.Unknown
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '25005888'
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
          entity: pcdc.DiseaseCharacteristics.gts_treatment.Not Reported
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '25005999'
    comments:
    - ''

```
</details>
