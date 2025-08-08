# Enum: ReviewSourceEnum 



URI: [ReviewSourceEnum](ReviewSourceEnum.md)

## Permissible Values

| Value | Meaning | Description |
| --- | --- | --- |
| Institutional | ncit:C185325 | Local institutional review process at treating institution |
| Central | ncit:C191951 | Review by a single person or group of laboratory test results, protocols, or ... |
| Central Review | ncit:C191951 | Review by a single person or group of laboratory test results, protocols, or ... |
| Unknown | ncit:C17998 | Reported as unknown by the data contributor |
| Not Reported | ncit:C43234 | Not provided or available |




## Slots

| Name | Description |
| ---  | --- |
| [review_source](review_source.md) |  |






## Identifier and Mapping Information







### Schema Source


* from schema: https://example.org/pcdc/schema






## LinkML Source

<details>
```yaml
name: ReviewSourceEnum
from_schema: https://example.org/pcdc/schema
rank: 1000
permissible_values:
  Institutional:
    text: Institutional
    description: Local institutional review process at treating institution.
    meaning: ncit:C185325
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.DiseaseSiteAssessment.review_source.Institutional
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '24006002'
    comments:
    - ''
  Central:
    text: Central
    description: Review by a single person or group of laboratory test results, protocols,
      or other data generated from multiple locations.
    meaning: ncit:C191951
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.DiseaseSiteAssessment.review_source.Central
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '24006001'
    comments:
    - ''
  Central Review:
    text: Central Review
    description: Review by a single person or group of laboratory test results, protocols,
      or other data generated from multiple locations.
    meaning: ncit:C191951
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.Diagnosis.review_source.Central Review
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '22004002'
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
          entity: pcdc.Diagnosis.review_source.Unknown
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '22004888'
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
          entity: pcdc.Diagnosis.review_source.Not Reported
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '22004999'
    comments:
    - ''

```
</details>
