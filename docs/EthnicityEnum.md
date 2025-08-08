# Enum: EthnicityEnum 



URI: [EthnicityEnum](EthnicityEnum.md)

## Permissible Values

| Value | Meaning | Description |
| --- | --- | --- |
| Hispanic or Latino | ncit:C17459 | A person of Cuban, Mexican, Puerto Rican, South or Central American, or other... |
| Not Hispanic or Latino | ncit:C41222 | A person not of Cuban, Mexican, Puerto Rican, South or Central American, or o... |
| Unknown | ncit:C17998 | Reported as unknown by the data contributor |
| Not Reported | ncit:C43234 | Not provided or available |




## Slots

| Name | Description |
| ---  | --- |
| [ethnicity](ethnicity.md) |  |






## Identifier and Mapping Information







### Schema Source


* from schema: https://example.org/pcdc/schema






## LinkML Source

<details>
```yaml
name: EthnicityEnum
from_schema: https://example.org/pcdc/schema
rank: 1000
permissible_values:
  Hispanic or Latino:
    text: Hispanic or Latino
    description: A person of Cuban, Mexican, Puerto Rican, South or Central American,
      or other Spanish culture or origin, regardless of race. The term, "Spanish origin,"
      can be used in addition to "Hispanic or Latino." (OMB)
    meaning: ncit:C17459
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.StudySubject.ethnicity.Hispanic or Latino
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '11013001'
    comments:
    - ''
  Not Hispanic or Latino:
    text: Not Hispanic or Latino
    description: A person not of Cuban, Mexican, Puerto Rican, South or Central American,
      or other Spanish culture or origin, regardless of race.
    meaning: ncit:C41222
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.StudySubject.ethnicity.Not Hispanic or Latino
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '11013002'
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
          entity: pcdc.StudySubject.ethnicity.Unknown
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '11013888'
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
          entity: pcdc.StudySubject.ethnicity.Not Reported
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '11013999'
    comments:
    - ''

```
</details>
