# Enum: CauseOfDeathEnum 



URI: [CauseOfDeathEnum](CauseOfDeathEnum.md)

## Permissible Values

| Value | Meaning | Description |
| --- | --- | --- |
| Disease Progression | ncit:C168970 | An indication that the subject has died due to the progression of their disea... |
| Post-Treatment Disease Complications | ncit:C168877 | A complication of the disease that occurred after treatment |
| Pre-Treatment Disease Complications | ncit:C168876 | A complication of the disease that existed prior to treatment |
| Secondary Malignancy | ncit:C4968 | A malignant neoplasm that arises from a pre-existing lower grade lesion, or a... |
| Treatment-Related Mortality | ncit:C166165 |  |
| Unrelated to Disease or Treatment | ncit:C17649 | The cause of death of the subject is unrelated to the disease or treatment th... |
| Other | ncit:C17649 | Different than the one(s) previously specified or mentioned |
| Not Reported | ncit:C43234 | Not provided or available |




## Slots

| Name | Description |
| ---  | --- |
| [cause_of_death](cause_of_death.md) |  |






## Identifier and Mapping Information







### Schema Source


* from schema: https://example.org/pcdc/schema






## LinkML Source

<details>
```yaml
name: CauseOfDeathEnum
from_schema: https://example.org/pcdc/schema
rank: 1000
permissible_values:
  Disease Progression:
    text: Disease Progression
    description: An indication that the subject has died due to the progression of
      their disease.
    meaning: ncit:C168970
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.SurvivalCharacteristics.cause_of_death.Disease Progression
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '14006777'
    comments:
    - ''
  Post-Treatment Disease Complications:
    text: Post-Treatment Disease Complications
    description: A complication of the disease that occurred after treatment.
    meaning: ncit:C168877
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.SurvivalCharacteristics.cause_of_death.Post-Treatment Disease
            Complications
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '14006777'
    comments:
    - ''
  Pre-Treatment Disease Complications:
    text: Pre-Treatment Disease Complications
    description: A complication of the disease that existed prior to treatment.
    meaning: ncit:C168876
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.SurvivalCharacteristics.cause_of_death.Pre-Treatment Disease
            Complications
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '14006777'
    comments:
    - ''
  Secondary Malignancy:
    text: Secondary Malignancy
    description: A malignant neoplasm that arises from a pre-existing lower grade
      lesion, or as a result of a primary lesion that has spread to secondary sites,
      or due to a complication of a cancer treatment.
    meaning: ncit:C4968
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.SurvivalCharacteristics.cause_of_death.Secondary Malignancy
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '14006777'
    comments:
    - 'D4CGNote: Use the Subsequent Malignant Neoplasm table for any additional details.
      Do not use CAUSE_OF_DEATH_DETAIL'
  Treatment-Related Mortality:
    text: Treatment-Related Mortality
    description: ''
    meaning: ncit:C166165
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.SurvivalCharacteristics.cause_of_death.Treatment-Related Mortality
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '14006777'
    comments:
    - 'D4CGNote: Use the Adverse Events table for any additional details. Do not use
      CAUSE_OF_DEATH_DETAIL'
  Unrelated to Disease or Treatment:
    text: Unrelated to Disease or Treatment
    description: The cause of death of the subject is unrelated to the disease or
      treatment that was given.
    meaning: ncit:C17649
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.SurvivalCharacteristics.cause_of_death.Unrelated to Disease
            or Treatment
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '14006777'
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
          entity: pcdc.SurvivalCharacteristics.cause_of_death.Other
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '14006888'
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
          entity: pcdc.SurvivalCharacteristics.cause_of_death.Not Reported
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '14006999'
    comments:
    - ''

```
</details>
