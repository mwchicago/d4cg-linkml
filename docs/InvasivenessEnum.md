# Enum: InvasivenessEnum 



URI: [InvasivenessEnum](InvasivenessEnum.md)

## Permissible Values

| Value | Meaning | Description |
| --- | --- | --- |
| No | ncit:C49487 | The non-affirmative response to a question |
| T1 Stage Finding | ncit:C48720 | A clinical and/or pathologic primary tumor TNM finding indicating that the ca... |
| T2 Stage Finding | ncit:C48724 | A general term that refers to a TNM finding of primary tumor growth beyond th... |
| TX Stage Finding | ncit:C48737 | A primary tumor TNM finding indicating that the status of the primary tumor c... |
| Yes | ncit:C49488 | The affirmative response to a question |
| Unknown | ncit:C17998 | Reported as unknown by the data contributor |
| Not Reported | ncit:C43234 | Not provided or available |




## Slots

| Name | Description |
| ---  | --- |
| [invasiveness](invasiveness.md) |  |






## Identifier and Mapping Information







### Schema Source


* from schema: https://example.org/pcdc/schema






## LinkML Source

<details>
```yaml
name: InvasivenessEnum
from_schema: https://example.org/pcdc/schema
rank: 1000
permissible_values:
  'No':
    text: 'No'
    description: The non-affirmative response to a question.
    meaning: ncit:C49487
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.DiseaseSiteAssessment.invasiveness.No
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '24031777'
    comments:
    - ''
  T1 Stage Finding:
    text: T1 Stage Finding
    description: A clinical and/or pathologic primary tumor TNM finding indicating
      that the cancer is limited to the site of growth.
    meaning: ncit:C48720
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.DiseaseSiteAssessment.invasiveness.T1 Stage Finding
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '24031777'
    comments:
    - ''
  T2 Stage Finding:
    text: T2 Stage Finding
    description: A general term that refers to a TNM finding of primary tumor growth
      beyond the level of in situ cancer, minimal subepithelial invasion, or minimal
      greatest diameter. The definition of T2 TNM finding depends on the specific
      type of cancer that it refers to; for example, for breast cancer it refers to
      primary tumor that is more than 2.0 cm, but not more than 5.0 cm in greatest
      dimension; for cutaneous melanoma it refers to primary tumor that is 1.01 to
      2 mm in thickness, with or without ulceration; for colorectal cancer it refers
      to primary tumor with invasion into the muscularis propria; and for bladder
      cancer it refers to primary tumor with invasion into the muscle layer.
    meaning: ncit:C48724
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.DiseaseSiteAssessment.invasiveness.T2 Stage Finding
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '24031777'
    comments:
    - ''
  TX Stage Finding:
    text: TX Stage Finding
    description: A primary tumor TNM finding indicating that the status of the primary
      tumor cannot be assessed.
    meaning: ncit:C48737
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.DiseaseSiteAssessment.invasiveness.TX Stage Finding
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '24031777'
    comments:
    - ''
  'Yes':
    text: 'Yes'
    description: The affirmative response to a question.
    meaning: ncit:C49488
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.DiseaseSiteAssessment.invasiveness.Yes
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '24031777'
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
          entity: pcdc.DiseaseSiteAssessment.invasiveness.Unknown
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '24031888'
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
          entity: pcdc.DiseaseSiteAssessment.invasiveness.Not Reported
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '24031999'
    comments:
    - ''

```
</details>
