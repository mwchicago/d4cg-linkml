# Enum: PerformanceScoreEnum 



URI: [PerformanceScoreEnum](PerformanceScoreEnum.md)

## Permissible Values

| Value | Meaning | Description |
| --- | --- | --- |
| Karnofsky, 0 | ncit:C105720 | Dead |
| Karnofsky, 10 | ncit:C105718 | Moribund, fatal processes progressing rapidly |
| Karnofsky, 100 | ncit:C105707 | Normal, no complaints, no evidence of disease |
| Karnofsky, 20 | ncit:C105716 | Hospitalization necessary, very sick, active supportive treatment necessary |
| Karnofsky, 30 | ncit:C105715 | Severely disabled, hospitalization is indicated although death is not imminen... |
| Karnofsky, 40 | ncit:C105714 | Disabled, requires special care and assistance |
| Karnofsky, 50 | ncit:C105713 | Requires considerable assistance and frequent medical care |
| Karnofsky, 60 | ncit:C105712 | Requires occaisional assistance, but is able to care for most of his needs |
| Karnofsky, 70 | ncit:C105711 | Cares for self, unable to carry on normal activity or able to do active work |
| Karnofsky, 80 | ncit:C105710 | Normal activity with effort, some signs or symptoms of disease |
| Karnofsky, 90 | ncit:C105709 | Able to carry on normal activity, minor signs or symptoms of disease |
| Lansky, 0 | ncit:C70538 | Unresponsive |
| Lansky, 10 | ncit:C70539 | Does not play nor get out of bed |
| Lansky, 100 | ncit:C69426 | Fully active, normal |
| Lansky, 20 | ncit:C70540 | Often sleeping; play is entirely limited to very passive activities |
| Lansky, 30 | ncit:C70541 | Stuck in bed; needs help even for quiet play |
| Lansky, 40 | ncit:C70542 | Mostly in bed; participates in quiet activities |
| Lansky, 50 | ncit:C69421 | Lying around much of the day, but gets dressed; no active play; participates ... |
| Lansky, 60 | ncit:C69422 | Up and around, but minimal active play; keeps busy with quieter activities |
| Lansky, 70 | ncit:C69423 | Both greater restriction of, and less time spent in, active play |
| Lansky, 80 | ncit:C69424 | Active, but gets tired more quickly |
| Lansky, 90 | ncit:C69425 | Minor restrictions with strenuous physical activity |




## Slots

| Name | Description |
| ---  | --- |
| [performance_score](performance_score.md) |  |






## Identifier and Mapping Information







### Schema Source


* from schema: https://example.org/pcdc/schema






## LinkML Source

<details>
```yaml
name: PerformanceScoreEnum
from_schema: https://example.org/pcdc/schema
rank: 1000
permissible_values:
  Karnofsky, 0:
    text: Karnofsky, 0
    description: Dead.
    meaning: ncit:C105720
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.DiseaseCharacteristics.performance_score.Karnofsky, 0
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '25009777'
    comments:
    - ''
  Karnofsky, 10:
    text: Karnofsky, 10
    description: Moribund, fatal processes progressing rapidly.
    meaning: ncit:C105718
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.DiseaseCharacteristics.performance_score.Karnofsky, 10
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '25009777'
    comments:
    - ''
  Karnofsky, 100:
    text: Karnofsky, 100
    description: Normal, no complaints, no evidence of disease.
    meaning: ncit:C105707
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.DiseaseCharacteristics.performance_score.Karnofsky, 100
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '25009777'
    comments:
    - ''
  Karnofsky, 20:
    text: Karnofsky, 20
    description: Hospitalization necessary, very sick, active supportive treatment
      necessary.
    meaning: ncit:C105716
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.DiseaseCharacteristics.performance_score.Karnofsky, 20
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '25009777'
    comments:
    - ''
  Karnofsky, 30:
    text: Karnofsky, 30
    description: Severely disabled, hospitalization is indicated although death is
      not imminent.
    meaning: ncit:C105715
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.DiseaseCharacteristics.performance_score.Karnofsky, 30
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '25009777'
    comments:
    - ''
  Karnofsky, 40:
    text: Karnofsky, 40
    description: Disabled, requires special care and assistance.
    meaning: ncit:C105714
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.DiseaseCharacteristics.performance_score.Karnofsky, 40
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '25009777'
    comments:
    - ''
  Karnofsky, 50:
    text: Karnofsky, 50
    description: Requires considerable assistance and frequent medical care.
    meaning: ncit:C105713
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.DiseaseCharacteristics.performance_score.Karnofsky, 50
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '25009777'
    comments:
    - ''
  Karnofsky, 60:
    text: Karnofsky, 60
    description: Requires occaisional assistance, but is able to care for most of
      his needs.
    meaning: ncit:C105712
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.DiseaseCharacteristics.performance_score.Karnofsky, 60
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '25009777'
    comments:
    - ''
  Karnofsky, 70:
    text: Karnofsky, 70
    description: Cares for self, unable to carry on normal activity or able to do
      active work.
    meaning: ncit:C105711
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.DiseaseCharacteristics.performance_score.Karnofsky, 70
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '25009777'
    comments:
    - ''
  Karnofsky, 80:
    text: Karnofsky, 80
    description: Normal activity with effort, some signs or symptoms of disease.
    meaning: ncit:C105710
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.DiseaseCharacteristics.performance_score.Karnofsky, 80
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '25009777'
    comments:
    - ''
  Karnofsky, 90:
    text: Karnofsky, 90
    description: Able to carry on normal activity, minor signs or symptoms of disease.
    meaning: ncit:C105709
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.DiseaseCharacteristics.performance_score.Karnofsky, 90
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '25009777'
    comments:
    - ''
  Lansky, 0:
    text: Lansky, 0
    description: Unresponsive.
    meaning: ncit:C70538
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.DiseaseCharacteristics.performance_score.Lansky, 0
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '25009777'
    comments:
    - ''
  Lansky, 10:
    text: Lansky, 10
    description: Does not play nor get out of bed.
    meaning: ncit:C70539
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.DiseaseCharacteristics.performance_score.Lansky, 10
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '25009777'
    comments:
    - ''
  Lansky, 100:
    text: Lansky, 100
    description: Fully active, normal.
    meaning: ncit:C69426
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.DiseaseCharacteristics.performance_score.Lansky, 100
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '25009777'
    comments:
    - ''
  Lansky, 20:
    text: Lansky, 20
    description: Often sleeping; play is entirely limited to very passive activities.
    meaning: ncit:C70540
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.DiseaseCharacteristics.performance_score.Lansky, 20
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '25009777'
    comments:
    - ''
  Lansky, 30:
    text: Lansky, 30
    description: Stuck in bed; needs help even for quiet play.
    meaning: ncit:C70541
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.DiseaseCharacteristics.performance_score.Lansky, 30
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '25009777'
    comments:
    - ''
  Lansky, 40:
    text: Lansky, 40
    description: Mostly in bed; participates in quiet activities.
    meaning: ncit:C70542
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.DiseaseCharacteristics.performance_score.Lansky, 40
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '25009777'
    comments:
    - ''
  Lansky, 50:
    text: Lansky, 50
    description: Lying around much of the day, but gets dressed; no active play; participates
      in all quiet play and activities.
    meaning: ncit:C69421
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.DiseaseCharacteristics.performance_score.Lansky, 50
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '25009777'
    comments:
    - ''
  Lansky, 60:
    text: Lansky, 60
    description: Up and around, but minimal active play; keeps busy with quieter activities.
    meaning: ncit:C69422
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.DiseaseCharacteristics.performance_score.Lansky, 60
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '25009777'
    comments:
    - ''
  Lansky, 70:
    text: Lansky, 70
    description: Both greater restriction of, and less time spent in, active play.
    meaning: ncit:C69423
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.DiseaseCharacteristics.performance_score.Lansky, 70
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '25009777'
    comments:
    - ''
  Lansky, 80:
    text: Lansky, 80
    description: Active, but gets tired more quickly.
    meaning: ncit:C69424
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.DiseaseCharacteristics.performance_score.Lansky, 80
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '25009777'
    comments:
    - ''
  Lansky, 90:
    text: Lansky, 90
    description: Minor restrictions with strenuous physical activity.
    meaning: ncit:C69425
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.DiseaseCharacteristics.performance_score.Lansky, 90
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '25009777'
    comments:
    - ''

```
</details>
