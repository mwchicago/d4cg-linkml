# Enum: ResponseCategoryEnum 



URI: [ResponseCategoryEnum](ResponseCategoryEnum.md)

## Permissible Values

| Value | Meaning | Description |
| --- | --- | --- |
| Bone Marrow Response | ncit:C173307 | The response of the bone marrow to the treatment |
| Central Nervous System Response | ncit:C168952 | The response of the central nervous system to treatment |
| Myeloid Sarcoma Response | ncit:C168965 | The response of the myeloid sarcoma to the treatment |
| Non-Target Lesions | ncit:C94535 | A qualitative or quantitative measurement of the response of a non-target les... |
| Overall Response | ncit:C96613 | An assessment of the overall response of the disease to the therapy |
| Target Lesions | ncit:C94534 | A qualitative or quantitative measurement of the response of a target lesion(... |
| Other | ncit:C17649 | Different than the one(s) previously specified or mentioned |
| Unknown | ncit:C17998 | Reported as unknown by the data contributor |
| Not Reported | ncit:C43234 | Not provided or available |




## Slots

| Name | Description |
| ---  | --- |
| [response_category](response_category.md) |  |






## Identifier and Mapping Information







### Schema Source


* from schema: https://example.org/pcdc/schema






## LinkML Source

<details>
```yaml
name: ResponseCategoryEnum
from_schema: https://example.org/pcdc/schema
rank: 1000
permissible_values:
  Bone Marrow Response:
    text: Bone Marrow Response
    description: The response of the bone marrow to the treatment.
    meaning: ncit:C173307
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.SubjectResponse.response_category.Bone Marrow Response
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '33004777'
    comments:
    - ''
  Central Nervous System Response:
    text: Central Nervous System Response
    description: The response of the central nervous system to treatment.
    meaning: ncit:C168952
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.SubjectResponse.response_category.Central Nervous System Response
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '33004777'
    comments:
    - ''
  Myeloid Sarcoma Response:
    text: Myeloid Sarcoma Response
    description: The response of the myeloid sarcoma to the treatment.
    meaning: ncit:C168965
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.SubjectResponse.response_category.Myeloid Sarcoma Response
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '33004777'
    comments:
    - ''
  Non-Target Lesions:
    text: Non-Target Lesions
    description: A qualitative or quantitative measurement of the response of a non-target
      lesion(s) to the therapy.
    meaning: ncit:C94535
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.SubjectResponse.response_category.Non-Target Lesions
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '33004777'
    comments:
    - ''
  Overall Response:
    text: Overall Response
    description: An assessment of the overall response of the disease to the therapy.
    meaning: ncit:C96613
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.SubjectResponse.response_category.Overall Response
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '33004777'
    comments:
    - ''
  Target Lesions:
    text: Target Lesions
    description: A qualitative or quantitative measurement of the response of a target
      lesion(s) to the therapy.
    meaning: ncit:C94534
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.SubjectResponse.response_category.Target Lesions
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '33004777'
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
          entity: pcdc.SubjectResponse.response_category.Other
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '33004888'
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
          entity: pcdc.SubjectResponse.response_category.Unknown
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '33004888'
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
          entity: pcdc.SubjectResponse.response_category.Not Reported
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '33004999'
    comments:
    - ''

```
</details>
