# Enum: CategoryEnum 



URI: [CategoryEnum](CategoryEnum.md)

## Permissible Values

| Value | Meaning | Description |
| --- | --- | --- |
| Bone Marrow Analysis | ncit:C173273 | A laboratory analysis of a sample of bone marrow |
| Cerebrospinal Fluid Analysis | ncit:C173272 | A laboratory analysis of a sample of cerebrospinal fluid |
| Peripheral Blood Analysis | ncit:C173271 | A laboratory analysis of a sample of peripheral blood |
| Unknown | ncit:C17998 | Reported as unknown by the data contributor |
| Not Reported | ncit:C43234 | Not provided or available |
| Chemotherapeutic Agent | ncit:C274 | A substance that inhibits the maturation, growth or spread of tumor cells |
| Concomitant Agent | ncit:C70902 | A pharmaceutical agent other than agent(s) tested in a given protocol that is... |
| Antineoplastic Agent | ncit:C274 |  |
| Supportive Care Agent | ncit:C70902 |  |




## Slots

| Name | Description |
| ---  | --- |
| [category](category.md) |  |






## Identifier and Mapping Information







### Schema Source


* from schema: https://example.org/pcdc/schema






## LinkML Source

<details>
```yaml
name: CategoryEnum
from_schema: https://example.org/pcdc/schema
rank: 1000
permissible_values:
  Bone Marrow Analysis:
    text: Bone Marrow Analysis
    description: A laboratory analysis of a sample of bone marrow.
    meaning: ncit:C173273
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.LaboratoryTest.category.Bone Marrow Analysis
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '17004001'
    comments:
    - ''
  Cerebrospinal Fluid Analysis:
    text: Cerebrospinal Fluid Analysis
    description: A laboratory analysis of a sample of cerebrospinal fluid.
    meaning: ncit:C173272
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.LaboratoryTest.category.Cerebrospinal Fluid Analysis
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '17004002'
    comments:
    - ''
  Peripheral Blood Analysis:
    text: Peripheral Blood Analysis
    description: A laboratory analysis of a sample of peripheral blood.
    meaning: ncit:C173271
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.LaboratoryTest.category.Peripheral Blood Analysis
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '17004003'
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
          entity: pcdc.LaboratoryTest.category.Unknown
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '17004888'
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
          entity: pcdc.LaboratoryTest.category.Not Reported
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '17004999'
    comments:
    - ''
  Chemotherapeutic Agent:
    text: Chemotherapeutic Agent
    description: A substance that inhibits the maturation, growth or spread of tumor
      cells.
    meaning: ncit:C274
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.Medication.category.Chemotherapeutic Agent
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '27007001'
    comments:
    - ''
  Concomitant Agent:
    text: Concomitant Agent
    description: A pharmaceutical agent other than agent(s) tested in a given protocol
      that is administered to or used by a subject either prior to or during the study.
      Supportive care and essential ancillary medications required by a treatment
      regimen should be clearly identified. A protocol's complete instructions including
      appropriate indication, dosage, administration route, schedule, restrictions
      to use, and any other relevant data should be explicitly stated. Concept also
      refers to substance(s) used prior or during the study that are not specified
      by the protocol.
    meaning: ncit:C70902
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.Medication.category.Concomitant Agent
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '27007002'
    comments:
    - ''
  Antineoplastic Agent:
    text: Antineoplastic Agent
    description: ''
    meaning: ncit:C274
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.Medication.category.Antineoplastic Agent
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '27007003'
    comments:
    - ''
  Supportive Care Agent:
    text: Supportive Care Agent
    description: ''
    meaning: ncit:C70902
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.Medication.category.Supportive Care Agent
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '27007004'
    comments:
    - ''

```
</details>
