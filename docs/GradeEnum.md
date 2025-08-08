# Enum: GradeEnum 



URI: [GradeEnum](GradeEnum.md)

## Permissible Values

| Value | Meaning | Description |
| --- | --- | --- |
| Norris Immature Teratoma Grading System, Grade 1 | ncit:C28077 | Tumor is well differentiated (low grade), system not specified |
| Norris Immature Teratoma Grading System, Grade 2 | ncit:C28078 | Tumor is moderately differentiated (intermediate grade), system not specified |
| Norris Immature Teratoma Grading System, Grade 3 | ncit:C28079 | Tumor is poorly differentiated (high grade) , system not specified |
| Unknown | ncit:C17998 | Reported as unknown by the data contributor |
| Not Reported | ncit:C43234 | Not provided or available |




## Slots

| Name | Description |
| ---  | --- |
| [grade](grade.md) |  |






## Identifier and Mapping Information







### Schema Source


* from schema: https://example.org/pcdc/schema






## LinkML Source

<details>
```yaml
name: GradeEnum
from_schema: https://example.org/pcdc/schema
rank: 1000
permissible_values:
  Norris Immature Teratoma Grading System, Grade 1:
    text: Norris Immature Teratoma Grading System, Grade 1
    description: Tumor is well differentiated (low grade), system not specified
    meaning: ncit:C28077
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.Diagnosis.grade.Norris Immature Teratoma Grading System, Grade
            1
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '22016001'
    comments:
    - ''
  Norris Immature Teratoma Grading System, Grade 2:
    text: Norris Immature Teratoma Grading System, Grade 2
    description: Tumor is moderately differentiated (intermediate grade), system not
      specified
    meaning: ncit:C28078
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.Diagnosis.grade.Norris Immature Teratoma Grading System, Grade
            2
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '22016002'
    comments:
    - ''
  Norris Immature Teratoma Grading System, Grade 3:
    text: Norris Immature Teratoma Grading System, Grade 3
    description: Tumor is poorly differentiated (high grade) , system not specified
    meaning: ncit:C28079
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.Diagnosis.grade.Norris Immature Teratoma Grading System, Grade
            3
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '22016003'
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
          entity: pcdc.Diagnosis.grade.Unknown
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '22016888'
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
          entity: pcdc.Diagnosis.grade.Not Reported
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '22016999'
    comments:
    - ''

```
</details>
