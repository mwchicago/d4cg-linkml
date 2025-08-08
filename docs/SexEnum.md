# Enum: SexEnum 



URI: [SexEnum](SexEnum.md)

## Permissible Values

| Value | Meaning | Description |
| --- | --- | --- |
| Male | ncit:C20197 | A person who belongs to the sex that normally produces sperm |
| Female | ncit:C16576 | A person who belongs to the sex that normally produces ova |
| Undifferentiated | ncit:C41438 | Sex could not be determined; not uniquely defined; undifferentiated |
| Not Reported | ncit:C43234 | Not provided or available |




## Slots

| Name | Description |
| ---  | --- |
| [sex](sex.md) |  |






## Identifier and Mapping Information







### Schema Source


* from schema: https://example.org/pcdc/schema






## LinkML Source

<details>
```yaml
name: SexEnum
from_schema: https://example.org/pcdc/schema
rank: 1000
permissible_values:
  Male:
    text: Male
    description: A person who belongs to the sex that normally produces sperm. The
      term is used to indicate biological sex distinctions, cultural gender role distinctions,
      or both.
    meaning: ncit:C20197
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.StudySubject.sex.Male
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '11011001'
    comments:
    - ''
  Female:
    text: Female
    description: A person who belongs to the sex that normally produces ova. The term
      is used to indicate biological sex distinctions, or cultural gender role distinctions,
      or both.
    meaning: ncit:C16576
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.StudySubject.sex.Female
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '11011002'
    comments:
    - ''
  Undifferentiated:
    text: Undifferentiated
    description: Sex could not be determined; not uniquely defined; undifferentiated.
    meaning: ncit:C41438
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.StudySubject.sex.Undifferentiated
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '11011003'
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
          entity: pcdc.StudySubject.sex.Not Reported
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '11011999'
    comments:
    - ''

```
</details>
