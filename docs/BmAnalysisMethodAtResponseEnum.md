# Enum: BmAnalysisMethodAtResponseEnum 



URI: [BmAnalysisMethodAtResponseEnum](BmAnalysisMethodAtResponseEnum.md)

## Permissible Values

| Value | Meaning | Description |
| --- | --- | --- |
| Morphology | ncit:C35867 | A light microscopic finding that describes the cellular characteristics and a... |
| Flow Cytometry | ncit:C16585 | A technique for counting, examining and sorting microscopic particles suspend... |
| Other | ncit:C17649 | Different than the one(s) previously specified or mentioned |
| Unknown | ncit:C17998 | Reported as unknown by the data contributor |
| Not Reported | ncit:C43234 | Not provided or available |




## Slots

| Name | Description |
| ---  | --- |
| [bm_analysis_method_at_response](bm_analysis_method_at_response.md) |  |






## Identifier and Mapping Information







### Schema Source


* from schema: https://example.org/pcdc/schema






## LinkML Source

<details>
```yaml
name: BmAnalysisMethodAtResponseEnum
from_schema: https://example.org/pcdc/schema
rank: 1000
permissible_values:
  Morphology:
    text: Morphology
    description: A light microscopic finding that describes the cellular characteristics
      and architectural patterns of cell populations in a tissue sample.
    meaning: ncit:C35867
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.SubjectResponse.bm_analysis_method_at_response.Morphology
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '33007001'
    comments:
    - ''
  Flow Cytometry:
    text: Flow Cytometry
    description: A technique for counting, examining and sorting microscopic particles
      suspended in a stream of fluid.
    meaning: ncit:C16585
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.SubjectResponse.bm_analysis_method_at_response.Flow Cytometry
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '33007002'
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
          entity: pcdc.SubjectResponse.bm_analysis_method_at_response.Other
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '33007888'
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
          entity: pcdc.SubjectResponse.bm_analysis_method_at_response.Unknown
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '33007888'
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
          entity: pcdc.SubjectResponse.bm_analysis_method_at_response.Not Reported
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '33007999'
    comments:
    - ''

```
</details>
