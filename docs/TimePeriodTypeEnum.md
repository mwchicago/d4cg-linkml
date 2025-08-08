# Enum: TimePeriodTypeEnum 



URI: [TimePeriodTypeEnum](TimePeriodTypeEnum.md)

## Permissible Values

| Value | Meaning | Description |
| --- | --- | --- |
| Disease Phase | ncit:C168878 | The stage or period of an individual's disease |
| Course | ncit:C187095 | The type of protocol treatment course administered with respect to Course Tim... |
| Cycle |  | A planned and repeated course of chemotherapy treatment administered to a pat... |




## Slots

| Name | Description |
| ---  | --- |
| [time_period_type](time_period_type.md) |  |






## Identifier and Mapping Information







### Schema Source


* from schema: https://example.org/pcdc/schema






## LinkML Source

<details>
```yaml
name: TimePeriodTypeEnum
from_schema: https://example.org/pcdc/schema
rank: 1000
permissible_values:
  Disease Phase:
    text: Disease Phase
    description: The stage or period of an individual's disease.
    meaning: ncit:C168878
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.Timing.time_period_type.Disease Phase
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '12004001'
    comments:
    - ''
  Course:
    text: Course
    description: The type of protocol treatment course administered with respect to
      Course Timing.
    meaning: ncit:C187095
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.Timing.time_period_type.Course
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '12004002'
    comments:
    - ''
  Cycle:
    text: Cycle
    description: A planned and repeated course of chemotherapy treatment administered
      to a patient as part of their cancer therapy.
    meaning: ''
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.Timing.time_period_type.Cycle
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '12004003'
    comments:
    - ''

```
</details>
