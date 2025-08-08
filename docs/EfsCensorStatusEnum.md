# Enum: EfsCensorStatusEnum 



URI: [EfsCensorStatusEnum](EfsCensorStatusEnum.md)

## Permissible Values

| Value | Meaning | Description |
| --- | --- | --- |
| Censored | ncit:C118962 | The status of a participant or subject in a study whose event or outcome of i... |
| Not Censored |  | The patient has experienced the event of interest within the study period and... |
| Not Reported | ncit:C43234 | Not provided or available |




## Slots

| Name | Description |
| ---  | --- |
| [efs_censor_status](efs_censor_status.md) |  |






## Identifier and Mapping Information







### Schema Source


* from schema: https://example.org/pcdc/schema






## LinkML Source

<details>
```yaml
name: EfsCensorStatusEnum
from_schema: https://example.org/pcdc/schema
rank: 1000
permissible_values:
  Censored:
    text: Censored
    description: The status of a participant or subject in a study whose event or
      outcome of interest has not yet occurred or has not been observed within the
      study's follow-up period. Censoring occurs when the event of interest has not
      happened to a participant by the end of the study or when they are lost to follow-up
      before the event occurs.
    meaning: ncit:C118962
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.StudySubject.efs_censor_status.Censored
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '11010001'
    comments:
    - ''
  Not Censored:
    text: Not Censored
    description: The patient has experienced the event of interest within the study
      period and has reached the endpoint being evaluated, such as disease progression,
      relapse, recurrence, or death, and their time to event can be accurately recorded
      and analyzed.
    meaning: ''
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.StudySubject.efs_censor_status.Not Censored
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '11010002'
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
          entity: pcdc.StudySubject.efs_censor_status.Not Reported
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '11010999'
    comments:
    - ''

```
</details>
