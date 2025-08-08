# Enum: SupportiveCareDetailEnum 



URI: [SupportiveCareDetailEnum](SupportiveCareDetailEnum.md)

## Permissible Values

| Value | Meaning | Description |
| --- | --- | --- |
| Treatment for Adverse Event | ncit:C88082 | Treatment administered to patients experiencing adverse events |
| Prevention of Adverse Event | ncit:C185654 | Practices or interventions to prevent an adverse event |
| Stem Cell Mobilization | ncit:C62604 | Therapy to cause release of stem cells from the bone marrow into the peripher... |
| Other | ncit:C17649 | Different than the one(s) previously specified or mentioned |




## Slots

| Name | Description |
| ---  | --- |
| [supportive_care_detail](supportive_care_detail.md) |  |






## Identifier and Mapping Information







### Schema Source


* from schema: https://example.org/pcdc/schema






## LinkML Source

<details>
```yaml
name: SupportiveCareDetailEnum
from_schema: https://example.org/pcdc/schema
rank: 1000
permissible_values:
  Treatment for Adverse Event:
    text: Treatment for Adverse Event
    description: Treatment administered to patients experiencing adverse events.
    meaning: ncit:C88082
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.Medication.supportive_care_detail.Treatment for Adverse Event
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '27016001'
    comments:
    - ''
  Prevention of Adverse Event:
    text: Prevention of Adverse Event
    description: Practices or interventions to prevent an adverse event.
    meaning: ncit:C185654
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.Medication.supportive_care_detail.Prevention of Adverse Event
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '27016002'
    comments:
    - ''
  Stem Cell Mobilization:
    text: Stem Cell Mobilization
    description: Therapy to cause release of stem cells from the bone marrow into
      the peripheral blood circulation for the purpose of collection.
    meaning: ncit:C62604
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.Medication.supportive_care_detail.Stem Cell Mobilization
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '27016003'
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
          entity: pcdc.Medication.supportive_care_detail.Other
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '27016888'
    comments:
    - ''

```
</details>
