# Enum: ReasonEnum 



URI: [ReasonEnum](ReasonEnum.md)

## Permissible Values

| Value | Meaning | Description |
| --- | --- | --- |
| Drug Not Available | ncit:C185643 | A particular drug is unavailable |
| Hematologic Toxicity | ncit:C15474 | A treatment designed to reduce or prevent damage to the hematologic system du... |
| Non-Hematologic Toxicity | ncit:C185641 | A toxicity that impairs or damages other than the hematologic system |
| Pre-Existing Organ Dysfunction | ncit:C185644 | Organ dysfunction that was present prior to evaluation |
| Scheduling Issues | ncit:C185642 | A problem scheduling an event |
| Subject Non-Compliance | ncit:C91752 | Failure of a patient to follow medical advice, take medication as directed, o... |
| Surgical Complications | ncit:C164157 | A disease or disorder that occurs during, soon after or as a result of a surg... |
| Other | ncit:C17649 | Different than the one(s) previously specified or mentioned |




## Slots

| Name | Description |
| ---  | --- |
| [reason](reason.md) |  |






## Identifier and Mapping Information







### Schema Source


* from schema: https://example.org/pcdc/schema






## LinkML Source

<details>
```yaml
name: ReasonEnum
from_schema: https://example.org/pcdc/schema
rank: 1000
permissible_values:
  Drug Not Available:
    text: Drug Not Available
    description: "A particular drug is unavailable.\t"
    meaning: ncit:C185643
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.ProtocolTreatmentModifications.reason.Drug Not Available
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '28006777'
    comments:
    - ''
  Hematologic Toxicity:
    text: Hematologic Toxicity
    description: A treatment designed to reduce or prevent damage to the hematologic
      system due to adverse events from other drug therapies.
    meaning: ncit:C15474
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.ProtocolTreatmentModifications.reason.Hematologic Toxicity
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '28006777'
    comments:
    - ''
  Non-Hematologic Toxicity:
    text: Non-Hematologic Toxicity
    description: "A toxicity that impairs or damages other than the hematologic system.\t"
    meaning: ncit:C185641
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.ProtocolTreatmentModifications.reason.Non-Hematologic Toxicity
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '28006777'
    comments:
    - ''
  Pre-Existing Organ Dysfunction:
    text: Pre-Existing Organ Dysfunction
    description: "Organ dysfunction that was present prior to evaluation.\t"
    meaning: ncit:C185644
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.ProtocolTreatmentModifications.reason.Pre-Existing Organ Dysfunction
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '28006777'
    comments:
    - ''
  Scheduling Issues:
    text: Scheduling Issues
    description: "A problem scheduling an event.\t"
    meaning: ncit:C185642
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.ProtocolTreatmentModifications.reason.Scheduling Issues
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '28006777'
    comments:
    - ''
  Subject Non-Compliance:
    text: Subject Non-Compliance
    description: Failure of a patient to follow medical advice, take medication as
      directed, or adhere to a prescribed course of treatment.
    meaning: ncit:C91752
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.ProtocolTreatmentModifications.reason.Subject Non-Compliance
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '28006777'
    comments:
    - ''
  Surgical Complications:
    text: Surgical Complications
    description: A disease or disorder that occurs during, soon after or as a result
      of a surgical procedure.
    meaning: ncit:C164157
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.ProtocolTreatmentModifications.reason.Surgical Complications
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '28006777'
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
          entity: pcdc.ProtocolTreatmentModifications.reason.Other
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '28006888'
    comments:
    - ''

```
</details>
