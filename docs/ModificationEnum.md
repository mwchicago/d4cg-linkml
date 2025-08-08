# Enum: ModificationEnum 



URI: [ModificationEnum](ModificationEnum.md)

## Permissible Values

| Value | Meaning | Description |
| --- | --- | --- |
| Delayed | ncit:C25476 | Time during which some action is awaited; inactivity resulting in something b... |
| Discontinued | ncit:C25484 | To stop or end, permanently or temporarily |
| Dose Reduction | ncit:C49505 | An indication that a medication schedule was modified by subtraction, either ... |
| New Agent Addition | ncit:C185633 | The addition of a new drug to a treatment |
| Not Given | ncit:C106487 | There was no excuse provided |
| Substitution | SO:1000002 | A sequence alteration where the length of the change in the variant is the sa... |
| Other | ncit:C17649 | Different than the one(s) previously specified or mentioned |




## Slots

| Name | Description |
| ---  | --- |
| [modification](modification.md) |  |






## Identifier and Mapping Information







### Schema Source


* from schema: https://example.org/pcdc/schema






## LinkML Source

<details>
```yaml
name: ModificationEnum
from_schema: https://example.org/pcdc/schema
rank: 1000
permissible_values:
  Delayed:
    text: Delayed
    description: Time during which some action is awaited; inactivity resulting in
      something being put off until a later time; the state of being slower or later.
    meaning: ncit:C25476
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.ProtocolTreatmentModifications.modification.Delayed
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '28004777'
    comments:
    - ''
  Discontinued:
    text: Discontinued
    description: To stop or end, permanently or temporarily.
    meaning: ncit:C25484
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.ProtocolTreatmentModifications.modification.Discontinued
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '28004777'
    comments:
    - ''
  Dose Reduction:
    text: Dose Reduction
    description: "An indication that a medication schedule was modified by subtraction,\
      \ either by changing the frequency, strength or amount.\t"
    meaning: ncit:C49505
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.ProtocolTreatmentModifications.modification.Dose Reduction
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '28004777'
    comments:
    - ''
  New Agent Addition:
    text: New Agent Addition
    description: "The addition of a new drug to a treatment.\t"
    meaning: ncit:C185633
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.ProtocolTreatmentModifications.modification.New Agent Addition
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '28004777'
    comments:
    - ''
  Not Given:
    text: Not Given
    description: There was no excuse provided.
    meaning: ncit:C106487
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.ProtocolTreatmentModifications.modification.Not Given
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '28004777'
    comments:
    - ''
  Substitution:
    text: Substitution
    description: A sequence alteration where the length of the change in the variant
      is the same as that of the reference.
    meaning: SO:1000002
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.ProtocolTreatmentModifications.modification.Substitution
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '28004777'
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
          entity: pcdc.ProtocolTreatmentModifications.modification.Other
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '28004888'
    comments:
    - ''

```
</details>
