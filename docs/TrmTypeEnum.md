# Enum: TrmTypeEnum 



URI: [TrmTypeEnum](TrmTypeEnum.md)

## Permissible Values

| Value | Meaning | Description |
| --- | --- | --- |
| Chemotherapy | ncit:C15632 | The use of synthetic or naturally-occurring chemicals for the treatment of di... |
| Immunotherapy | ncit:C15262 | Therapy designed to induce changes in a patient's immune status in order to t... |
| Stem Cell Transplant | ncit:C15431 | A therapeutic procedure that involves the transplantation of hematopoietic st... |
| Not Reported | ncit:C43234 | Not provided or available |




## Slots

| Name | Description |
| ---  | --- |
| [trm_type](trm_type.md) |  |






## Identifier and Mapping Information







### Schema Source


* from schema: https://example.org/pcdc/schema






## LinkML Source

<details>
```yaml
name: TrmTypeEnum
from_schema: https://example.org/pcdc/schema
rank: 1000
permissible_values:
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
          entity: pcdc.SurvivalCharacteristics.trm_type.Chemotherapy
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '14008001'
    comments:
    - ''
  Immunotherapy:
    text: Immunotherapy
    description: Therapy designed to induce changes in a patient's immune status in
      order to treat disease.
    meaning: ncit:C15262
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.SurvivalCharacteristics.trm_type.Immunotherapy
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '14008002'
    comments:
    - ''
  Stem Cell Transplant:
    text: Stem Cell Transplant
    description: A therapeutic procedure that involves the transplantation of hematopoietic
      stem cells, either with the patient as their own donor or from a donor to a
      patient. This can be used for treatment of malignant and non-malignant diseases.
    meaning: ncit:C15431
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.SurvivalCharacteristics.trm_type.Stem Cell Transplant
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '14008003'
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
          entity: pcdc.SurvivalCharacteristics.trm_type.Not Reported
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '14008999'
    comments:
    - ''

```
</details>
