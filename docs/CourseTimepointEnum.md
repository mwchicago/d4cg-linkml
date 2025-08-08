# Enum: CourseTimepointEnum 



URI: [CourseTimepointEnum](CourseTimepointEnum.md)

## Permissible Values

| Value | Meaning | Description |
| --- | --- | --- |
| Start |  | The beginning of the protocol treatment course |
| During |  | At some time between the beginning and the end of the protocol treatment cour... |
| End |  | The end of the protocol treatment course |




## Slots

| Name | Description |
| ---  | --- |
| [course_timepoint](course_timepoint.md) |  |






## Identifier and Mapping Information







### Schema Source


* from schema: https://example.org/pcdc/schema






## LinkML Source

<details>
```yaml
name: CourseTimepointEnum
from_schema: https://example.org/pcdc/schema
rank: 1000
permissible_values:
  Start:
    text: Start
    description: The beginning of the protocol treatment course.
    meaning: ''
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.GeneticAnalysis.course_timepoint.Start
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '18050001'
    comments:
    - ''
  During:
    text: During
    description: At some time between the beginning and the end of the protocol treatment
      course.
    meaning: ''
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.GeneticAnalysis.course_timepoint.During
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '18050002'
    comments:
    - ''
  End:
    text: End
    description: The end of the protocol treatment course.
    meaning: ''
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.GeneticAnalysis.course_timepoint.End
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '18050003'
    comments:
    - ''

```
</details>
