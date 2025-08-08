# Enum: LkssWithDiseaseEnum 



URI: [LkssWithDiseaseEnum](LkssWithDiseaseEnum.md)

## Permissible Values

| Value | Meaning | Description |
| --- | --- | --- |
| Yes | ncit:C49488 | The affirmative response to a question |
| No | ncit:C49487 | The non-affirmative response to a question |
| Not Reported | ncit:C43234 | Not provided or available |




## Slots

| Name | Description |
| ---  | --- |
| [lkss_with_disease](lkss_with_disease.md) |  |






## Identifier and Mapping Information







### Schema Source


* from schema: https://example.org/pcdc/schema






## LinkML Source

<details>
```yaml
name: LkssWithDiseaseEnum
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
          entity: pcdc.SurvivalCharacteristics.lkss_with_disease.Yes
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '14011001'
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
          entity: pcdc.SurvivalCharacteristics.lkss_with_disease.No
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '14011002'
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
          entity: pcdc.SurvivalCharacteristics.lkss_with_disease.Not Reported
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '14011999'
    comments:
    - ''

```
</details>
