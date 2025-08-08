# Enum: MarginsEnum 



URI: [MarginsEnum](MarginsEnum.md)

## Permissible Values

| Value | Meaning | Description |
| --- | --- | --- |
| Gross Total Resection, Unknown Margins |  |  |
| Incomplete Resection |  |  |
| R0 - Complete Resection, Negative | C139578 |  |
| R0 - Complete Resection, Negative Margins | ncit:C139578 | No detectable presence of residual tumor after treatment |
| R1 - Complete Resection, Positive | C139579 |  |
| R1 - Complete Resection, Positive Margins | ncit:C139579 | Presence of microscopic residual tumor after treatment |
| R2 - Gross Residual Disease | ncit:C139580 | Presence of macroscopic residual tumor after treatment |
| Unknown | ncit:C17998 | Reported as unknown by the data contributor |
| Not Reported | ncit:43234 | Not provided or available |




## Slots

| Name | Description |
| ---  | --- |
| [margins](margins.md) |  |






## Identifier and Mapping Information







### Schema Source


* from schema: https://example.org/pcdc/schema






## LinkML Source

<details>
```yaml
name: MarginsEnum
from_schema: https://example.org/pcdc/schema
rank: 1000
permissible_values:
  Gross Total Resection, Unknown Margins:
    text: Gross Total Resection, Unknown Margins
    description: ''
    meaning: ''
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.BiopsyAndSurgicalProcedures.margins.Gross Total Resection,
            Unknown Margins
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '26012777'
    comments:
    - ''
  Incomplete Resection:
    text: Incomplete Resection
    description: ''
    meaning: ''
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.BiopsyAndSurgicalProcedures.margins.Incomplete Resection
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '26012777'
    comments:
    - ''
  R0 - Complete Resection, Negative:
    text: R0 - Complete Resection, Negative
    description: ''
    meaning: C139578
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.BiopsyAndSurgicalProcedures.margins.R0 - Complete Resection,
            Negative
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '26012777'
    comments:
    - ''
  R0 - Complete Resection, Negative Margins:
    text: R0 - Complete Resection, Negative Margins
    description: No detectable presence of residual tumor after treatment
    meaning: ncit:C139578
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.BiopsyAndSurgicalProcedures.margins.R0 - Complete Resection,
            Negative Margins
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '26012777'
    comments:
    - ''
  R1 - Complete Resection, Positive:
    text: R1 - Complete Resection, Positive
    description: ''
    meaning: C139579
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.BiopsyAndSurgicalProcedures.margins.R1 - Complete Resection,
            Positive
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '26012777'
    comments:
    - ''
  R1 - Complete Resection, Positive Margins:
    text: R1 - Complete Resection, Positive Margins
    description: Presence of microscopic residual tumor after treatment.
    meaning: ncit:C139579
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.BiopsyAndSurgicalProcedures.margins.R1 - Complete Resection,
            Positive Margins
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '26012777'
    comments:
    - ''
  R2 - Gross Residual Disease:
    text: R2 - Gross Residual Disease
    description: Presence of macroscopic residual tumor after treatment.
    meaning: ncit:C139580
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.BiopsyAndSurgicalProcedures.margins.R2 - Gross Residual Disease
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '26012777'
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
          entity: pcdc.BiopsyAndSurgicalProcedures.margins.Unknown
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '26012888'
    comments:
    - ''
  Not Reported:
    text: Not Reported
    description: Not provided or available.
    meaning: ncit:43234
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.BiopsyAndSurgicalProcedures.margins.Not Reported
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '26012999'
    comments:
    - ''

```
</details>
