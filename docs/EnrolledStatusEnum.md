# Enum: EnrolledStatusEnum 



URI: [EnrolledStatusEnum](EnrolledStatusEnum.md)

## Permissible Values

| Value | Meaning | Description |
| --- | --- | --- |
| Enrolled | ncit:C142715 | The study subject is enrolled |
| Not Enrolled | ncit:C168929 | The study subject is not enrolled |




## Slots

| Name | Description |
| ---  | --- |
| [enrolled_status](enrolled_status.md) |  |






## Identifier and Mapping Information







### Schema Source


* from schema: https://example.org/pcdc/schema






## LinkML Source

<details>
```yaml
name: EnrolledStatusEnum
from_schema: https://example.org/pcdc/schema
rank: 1000
permissible_values:
  Enrolled:
    text: Enrolled
    description: The study subject is enrolled.
    meaning: ncit:C142715
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.StudySubject.enrolled_status.Enrolled
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '11005001'
    comments:
    - ''
  Not Enrolled:
    text: Not Enrolled
    description: The study subject is not enrolled.
    meaning: ncit:C168929
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.StudySubject.enrolled_status.Not Enrolled
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '11005002'
    comments:
    - ''

```
</details>
