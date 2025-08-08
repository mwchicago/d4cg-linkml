# Enum: ClassificationEnum 



URI: [ClassificationEnum](ClassificationEnum.md)

## Permissible Values

| Value | Meaning | Description |
| --- | --- | --- |
| Primary | C8509 |  |
| Metastatic | C3261 |  |
| Regional |  |  |
| Unknown | C17998 | Reported as unknown by the data contributor |
| Not Reported | C43234 | Not provided or available |
| Regional Nodes |  |  |




## Slots

| Name | Description |
| ---  | --- |
| [classification](classification.md) |  |






## Identifier and Mapping Information







### Schema Source


* from schema: https://example.org/pcdc/schema






## LinkML Source

<details>
```yaml
name: ClassificationEnum
from_schema: https://example.org/pcdc/schema
rank: 1000
permissible_values:
  Primary:
    text: Primary
    description: ''
    meaning: C8509
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.RadiationTherapy.classification.Primary
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '29007001'
    comments:
    - ''
  Metastatic:
    text: Metastatic
    description: ''
    meaning: C3261
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.RadiationTherapy.classification.Metastatic
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '29007003'
    comments:
    - ''
  Regional:
    text: Regional
    description: ''
    meaning: ''
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.BiopsyAndSurgicalProcedures.classification.Regional
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '26006002'
    comments:
    - ''
  Unknown:
    text: Unknown
    description: Reported as unknown by the data contributor.
    meaning: C17998
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.BiopsyAndSurgicalProcedures.classification.Unknown
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '26006888'
    comments:
    - ''
  Not Reported:
    text: Not Reported
    description: Not provided or available.
    meaning: C43234
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.BiopsyAndSurgicalProcedures.classification.Not Reported
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '26006999'
    comments:
    - ''
  Regional Nodes:
    text: Regional Nodes
    description: ''
    meaning: ''
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.RadiationTherapy.classification.Regional Nodes
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '29007002'
    comments:
    - ''

```
</details>
